# Research: sources/elfutils/backends/aarch64_corenote.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_corenote.c`
Purpose: describes AArch64 Linux core-note register layouts and extra note item tables. It maps `NT_PRSTATUS`, FP regs, TLS, syscall, MTE, PAC, and HW breakpoint/watch notes into `Ebl_Register_Location`/`Ebl_Core_Item` arrays, then delegates common parsing to `linux-core-note.c`.

Dependencies: ELF note constants, struct-offset macros from `linux-core-note.c`, and backend macros like `EXTRA_ITEMS`. Integration role: makes readelf/libebl understand AArch64 core dumps beyond the base register set.

Risks/study notes: offsets and sizes are ABI-critical; small mistakes silently corrupt decoded registers. The explicit invisible padding item in HW breakpoint/watch groups is a notable workaround for formatter iteration behavior.
