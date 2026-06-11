# Research: sources/binutils-gdb/sim/frv/frv.c

Source group: `group-000612-4a3475ae4c9b`
Grouped report: `Docs/researches/groups/group-000612-4a3475ae4c9b_research.md`

## `sources/binutils-gdb/sim/frv/frv.c`
Core FR-V simulator support implementation. This file provides debugger/register access (`frvbf_fetch_register`, `frvbf_store_register`), register handler wrappers for GR/FR/SPR/CPR and composite views (hi/lo, double, quad), PSR/TBR/BPSR/CCR/CCCR/SR accessors, quad load/store helpers, arithmetic helper semantics, media helpers, non-excepting flag support, condition-register logic, and cache preload/invalidate/flush frontends.

Important symbols include alignment check helpers (`check_register_alignment`, `check_fr_register_alignment`, `check_memory_alignment`) that queue architecture-dependent interrupts instead of just faulting locally, the PSR/SR context-switch path (`frvbf_h_psr_s_set_handler`, `frvbf_switch_supervisor_user_context`), division helpers with non-excepting handling, saturating/media arithmetic helpers (`frvbf_media_cut_ss`, `frvbf_iacc_cut`, `frvbf_shift_left_arith_saturate`), and `frvbf_force_update`, which marks queued writes as mandatory even under imprecise exceptions. `frvbf_write_next_vliw_addr_to_LR` is a global side-channel used by delayed LR updates after writeback.

Dependencies include `sim-main.h`, CGEN engine/memory/parallel-write headers, BFD machine IDs, cache APIs, and interrupt helpers from `interrupts.c`. Integration role is to turn raw CPU arrays into architecturally-correct access semantics, especially around privilege, alignment, composite registers, media/FPU quirks, and cache-visible memory behavior. Risks include subtle machine-variant branches, host-endian vs target-endian unions for FP register packing, and correctness sensitivity around queued writes versus immediate state reads. Study note: this file is the semantic “glue” between generated instruction bodies and the underlying machine state.
