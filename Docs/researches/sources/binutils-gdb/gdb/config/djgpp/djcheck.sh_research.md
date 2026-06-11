# Research: sources/binutils-gdb/gdb/config/djgpp/djcheck.sh

Source group: `group-000291-debb4a167d91`
Grouped report: `Docs/researches/groups/group-000291-debb4a167d91_research.md`

## `sources/binutils-gdb/gdb/config/djgpp/djcheck.sh`
Purpose: simple DJGPP-specific test runner for GDB executable output comparison.

Important symbols/configuration:
- `GDB=${ORIGDIR}/../gdb.exe`.
- Recurses through subdirectories from `find`.
- For each `*.out`, feeds `${base}.in` into GDB, normalizes volatile output with `sed`, writes `${base}.tst`, and diffs against expected output.
- Special-cases `dbx.out` to pass `-dbx`.

Dependencies and integration:
- Depends on DOS build artifact `gdb.exe`.
- Uses shell tools: `find`, `basename`, `sed`, `diff`, `rm`.
- Assumes test directories contain paired `.in` and `.out` files.

Integration role:
- Lightweight regression harness for DOS-hosted builds where the full normal test workflow may not be used.

Risks:
- Very output-format-sensitive; the sed normalization only handles a few variable fields.
- Unquoted shell variables/paths make whitespace-sensitive environments risky.
- Uses `find $ORIGDIR -type d ! -ipath $ORIGDIR`, which assumes path syntax and shell behavior compatible with the expected DJGPP environment.

Study notes:
- This is a legacy script-style smoke/regression runner, not DejaGnu-level testing.
