# Research: sources/bpf-next/arch/m68k/ifpsp060/src/isp.S

Source group: `group-000757-c2d9047e2704`
Grouped report: `Docs/researches/groups/group-000757-c2d9047e2704_research.md`

## `sources/bpf-next/arch/m68k/ifpsp060/src/isp.S`
Purpose: full 68060 integer software package for unimplemented integer-instruction exceptions. It provides the exception entry table, OS callout stubs, exception-frame manipulation, effective-address decoding, operand fetch/store helpers, arithmetic emulation, and in-package locked `cas/cas2` core routines.

Important symbols/configuration:
- `_060ISP_TABLE` is the package’s branch-table/export surface; named offsets (`_off_chk`, `_off_divbyzero`, `_off_trace`, `_off_access`, `_off_done`, `_off_cas*`, `_off_*mem*`) drive the callout stubs.
- `_real_*`, `_imem_*`, `_dmem_*`, `_isp_done` are thin indirect trampolines through the table, letting the surrounding system supply handlers for faults, memory access, and CAS services.
- Exception-frame constants (`EXC_ISR`, `EXC_IPC`, `EXC_DREGS`, `EXC_AREGS`, `EXC_EXTWPTR`, `EXC_OPWORD`, `EXC_EXTWORD`, etc.) define a software shadow frame rooted at `%a6`.
- `SPCOND_FLG` and its bits (`mia7_flg`, `mda7_flg`, `ichk_flg`, `idbyz_flg`, `restore_flg`, `immed_flg`) track side conditions during emulation.
- `_isp_unimp` is the main dispatcher: save user-visible regs, fetch instruction words, classify the opcode, call `_mul64`, `_div64`, `_moveperipheral`, `_compandset`, `_compandset2`, or `_chk2_cmp2`, then convert the original trap frame into trace/chk/divbyzero/access-error frames when required.
- `_calc_ea` is a full EA decoder with a jump table covering `(An)`, `-(An)`, `(An)+`, displacement, indexed/memory-indirect, absolute, PC-relative, and immediate forms.
- Arithmetic helpers `_div64` and `_mul64` mirror the standalone library algorithms but operate on the saved exception-state image and set `EXC_CC`.
- CAS support splits into setup/teardown (`_compandset`, `_compandset2`, `_isp_cas_finish`, `_isp_cas2_finish`, restart/terminate helpers) and core locked sequences (`_isp_cas`, `_isp_cas2`) between `_CASLO` and `_CASHI`.

Dependencies:
- Heavy external dependency on host-supplied callouts: `_real_chk`, `_real_divbyzero`, `_real_trace`, `_real_access`, `_real_cas`, `_real_cas2`, `_real_lock_page`, `_real_unlock_page`, `_imem_read_*`, `_dmem_read_*`, `_dmem_write_*`.
- Uses privileged/control instructions and 68060-specific microarchitectural ops: `movc %sfc/%dfc/%buscr`, `plpaw`, `plpar`, `cpushl`, `movs`.
- Assumes trap-frame formats and vector-offset values for unimplemented-instruction, trace, chk, divide-by-zero, and access-error exceptions.

Integration role:
- This file is the core runtime bridge between a 68060 exception and software completion of missing integer instructions.
- It abstracts OS interaction via the table-driven stubs while keeping CPU-semantic details local: frame conversion, EA handling, condition-code synthesis, and locked CAS bus sequences.

Risks:
- Very high ABI fragility: stack-frame offsets, vector-format rewriting, and callout table offsets must match exactly.
- Access-error handling is intertwined with EA side effects; missed `isp_restore` paths would corrupt `An` for `-(An)` / `(An)+`.
- The CAS/CAS2 core depends on page locking, ATC preload, cache push, and BUSCR lock sequencing; any host/environment mismatch could break atomicity or fault behavior.
- Several comments explicitly assume `%sfc == %dfc` and that page-lock callouts make later `plpaw/plpar/movs` fault-free.
- Trace/divide-by-zero/chk frame synthesis is hand-built and easy to get wrong if surrounding stack format expectations differ.

Study notes:
- Read in layers: first `_060ISP_TABLE` and stubs, then `_isp_unimp`, then `_calc_ea`, then the per-instruction emulators, and only then the `_isp_cas*` core.
- `_calc_ea` is the main decoder/reference for addressing-mode side effects, especially `SPCOND_FLG`.
- `_isp_cas_inrange` plus `_CASLO`/`_CASHI` show that the package expects OS fault handlers to identify whether a fault happened inside its internal CAS engine.
- `_div64`/`_mul64` closely parallel `ilsp.S`, which is useful when comparing trap-based versus subroutine-based emulation paths.
