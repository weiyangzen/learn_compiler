# Research: sources/bpf-next/tools/testing/selftests/kselftest_install.sh

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest_install.sh`
- Purpose: convenience installer script for kselftests.
- Important behavior: enforces execution from the `selftests` top-level directory, chooses default install dir `$(pwd)/kselftest_install` unless an existing target dir is provided, then runs `KSFT_INSTALL_PATH="$install_dir" make install`.
- Dependencies/integration: shells out to the selftests build system; no direct file copying logic exists here.
- Risks: uses backticks/old shell style and depends on current working directory naming; it refuses to create a non-existent destination.
- Study notes: this is a thin wrapper around `make install`, not a general installer framework.
