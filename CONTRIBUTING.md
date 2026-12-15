# Contributing to Sapling

Thanks for helping Sapling grow! Bug reports, ideas, bank-message samples and pull requests are all welcome.

## Ways to help

- **Report a bug** or **suggest a feature**: open an issue with one of the templates.
- **Add support for a bank or e-wallet**: open a "Bank message not recognised" issue with a sample notification. Replace account numbers, names and balances with fake values first – never paste real personal data.
- **Improve translations**: strings live in `apps/mobile/lib/ui/core/l10n/app_en.arb` and `app_vi.arb` (and `web/i18n.js` for the demo). Every string must exist in both languages.
- **Write code**: pick an open issue, or open one first for anything bigger than a small fix, so we can agree on the approach.

## Project layout

See [Project structure](README.md#project-structure) in the README. In short: the Flutter app is in `apps/mobile`, shared packages in `packages/`, the Firebase backend in `backend/firebase`, and the live demo (v1 web app) in `web/`.

## Development setup

```bash
flutter pub get                                              # whole workspace, from the repo root
(cd apps/mobile && dart run build_runner build && flutter gen-l10n)
flutter analyze apps/mobile packages                         # must report no issues
(cd packages/vn_finance_parser && dart test) && (cd apps/mobile && flutter test)
npm test                                                     # web demo parser tests
```

The Firebase client config (`apps/mobile/lib/config/firebase_options.dart`, `apps/mobile/android/app/google-services.json`) is not in the repository, and the app needs it to build. Create a free Firebase project and run `flutterfire configure` in `apps/mobile` to generate both files for it. Parser and model work (`packages/vn_finance_parser`, `apps/mobile/test/domain`) runs without it.

## Pull requests

- Branch from `develop` and open the pull request against `develop`; `main` is the release branch.
- Keep changes small and focused, with a clear title in the [Conventional Commits](https://www.conventionalcommits.org/) style (`feat:`, `fix:`, `docs:`…).
- Follow the existing architecture (official Flutter guide, MVVM: `ui/<feature>/{view_models,widgets}`, `data/{repositories,services}`, `domain/`). Platform code belongs in the plugin packages.
- Add or update tests for parsers, models and repositories you touch; `flutter analyze` must stay clean.
- UI changes: add both English and Vietnamese strings, check light and dark themes, and attach a screenshot.
- Parser changes (`packages/vn_finance_parser`): keep the web demo parser (`web/*.js`) in sync and add test cases to both.

## License

By contributing you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
