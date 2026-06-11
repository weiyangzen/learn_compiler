# Research: sources/binutils-gdb/gdb/ia64-tdep.c

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/ia64-tdep.c`
- Purpose: core IA-64 GDB target-dependent implementation, covering register metadata, bundle/slot instruction decoding, software breakpoints, prologue analysis, frame unwinding, inferior-call ABI support, function descriptors, and optional libunwind integration.
- Important symbols/configuration: `SLOT_MULTIPLIER`, `BUNDLE_LEN`, `IA64_BREAKPOINT`, `NUM_IA64_RAW_REGS`, pseudo-register range (`V32_REGNUM`, `VP0_REGNUM`, `VBOF_REGNUM`), `ia64_frame_cache`, and `ia64_gdbarch_init` which wires nearly all IA-64 `gdbarch` hooks.
- Dependencies: heavy use of GDB frame/regcache/target abstractions, ELF program headers for unwind-table discovery, `infcall` for inferior calls, and optionally `libunwind-ia64` via `HAVE_LIBUNWIND_IA64_H`.
- Integration role: this is the architecture glue layer that makes generic GDB services understand IA-64 specifics such as 16-byte bundles with 41-bit slots, rotating register frames, NaT bits, `.opd` function descriptors, and OSABI overrides.
- Breakpoint handling is unusually delicate because slot addresses are bit-granular while GDB breakpoint APIs are byte-granular; `ia64_memory_insert_breakpoint`, `ia64_memory_remove_breakpoint`, and `ia64_breakpoint_from_pc` preserve adjacent slot bits and explicitly handle split `L+X` instructions.
- Unwinding has two paths: a manual prologue scanner (`examine_prologue`, `ia64_frame_prev_register`) and a libunwind-backed path; both must reconstruct RSE-backed stacked registers, predicate rotation, NaT collections, and previous-frame `bsp/cfm`.
- ABI/call support is substantial: `ia64_return_value`, `ia64_push_dummy_call`, `ia64_find_global_pointer`, `find_func_descr`, and HFA detection implement IA-64 calling/return rules, including hidden struct returns and synthetic function descriptors when `.opd` entries are absent.
- Risks/study notes: the file encodes many architecture magic constants and instruction masks by hand, so small changes can silently break unwinding or breakpoints; the most valuable study path is `ia64_gdbarch_init` -> breakpoint helpers -> prologue/frame cache -> inferior-call helpers -> optional libunwind callbacks.
