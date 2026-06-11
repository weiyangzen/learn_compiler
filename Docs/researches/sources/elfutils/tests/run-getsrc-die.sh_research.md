# Research: sources/elfutils/tests/run-getsrc-die.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-getsrc-die.sh`
Purpose: checks address-to-source lookup through `dwarf_addrdie` + `dwarf_getsrc_die`, matching behavior expected from `addr2line`/`dwfl_module_getsrc`.

Important symbols/configuration: three expected-output tempfiles (`good1.out`, `good2.out`, `good3.out`); tests run both with original fixtures and after `objcopy --remove-section .debug_aranges`.

Dependencies/integration: uses `getsrc_die`, `objcopy`, several inline-heavy fixtures, tempfiles, and `test-subr.sh`. It validates fallback from `.debug_aranges` to other lookup paths.

Risks/study notes: early `objcopy ... || exit 0` means the stripped-aranges half is skipped if the host toolchain cannot edit fixtures. The main edge case is lookup correctness without `.debug_aranges`.
