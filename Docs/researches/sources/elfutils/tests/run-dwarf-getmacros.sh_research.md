# Research: sources/elfutils/tests/run-dwarf-getmacros.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-dwarf-getmacros.sh`
- Purpose/integration: exact-output validation for macro decoding across legacy macro sections, nested include stacks, invalid opcode handling, and DWP/split-DWARF CUs. Important inputs are fixed offsets like `0xb` and `0x84`, plus very large golden macro expansions that encode expected parser behavior.
- Risks/study notes: expectations are compiler-version and producer-format sensitive, so this file is intentionally brittle but high value. The comment excludes one ambiguous `testfile-dwp-4` case because of a referenced GCC bug.
