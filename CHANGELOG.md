# Changes

## Unreleased

- Fix command-line runner error diagnostics on runtimes that do not expose
  inherited exception fields as bare variables.
- Skip nested `zuzu-js` command-runner checks where child arguments are not
  propagated by `Proc.run`.

## 0.0.1

- Initial trial release.
- Provides `lang/forth` with a pure-Zuzu ANS Forth-style interpreter.
- Adds the `forth.zzs` command-line runner.
