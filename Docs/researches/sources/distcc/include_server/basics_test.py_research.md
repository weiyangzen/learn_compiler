# Research: sources/distcc/include_server/basics_test.py

## Purpose
`basics_test.py` is a focused unittest module for `include_server.basics`, concentrating on `ClientRootKeeper` path validation, directory creation, and cleanup behavior.

## Important APIs/Data Structures
- `BasicsTest(unittest.TestCase)` contains `test_ClientRootKeeper` and `test_ClientRootKeeper_Deletions`.
- The tests monkeypatch `tempfile.mkdtemp` and `os.makedirs` to control generated paths.
- They assert on `basics.ClientRootKeeper` fields such as `client_root` and `_client_root_before_padding`.

## Control Flow
`setUp` forces `basics.opt_debug_pattern = 1`. The first test verifies invalid `DISTCC_CLIENT_TMP` values raise `SystemExit`, then mocks temp-directory creation to assert naming conventions and padding rules for one- and two-level temp roots. The second test creates real temporary directories under `/tmp`, exercises `ClientRootMakedir` and `CleanOutClientRoots`, and checks whether expected directories exist or are removed.

## Dependencies
- Standard `os`, `tempfile`, and `unittest`.
- The local `basics` module.

## Integration Points
- Intended to be run by the include-server test hook in `Makefile.in`, which sets `PYTHONPATH` to the built extension directory and executes test scripts from `include_server/`.

## Risks
- The file imports `basics` directly, so test execution depends on current working directory or `PYTHONPATH`.
- The second deletion test contains a suspicious `assertTrue(os.path.isdir, client_root_keeper._client_root_before_padding)` call shape, which likely does not test what was intended.
- Tests are Unix-centric because they create directories under `/tmp`.

## Test/Build Signals
This file is itself a test signal. Passing means the include server’s temp-root invariants and cleanup paths still match the expectations encoded in `ClientRootKeeper`.
