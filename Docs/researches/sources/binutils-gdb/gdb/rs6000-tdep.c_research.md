# Research: sources/binutils-gdb/gdb/rs6000-tdep.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/rs6000-tdep.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/rs6000-tdep.c/chunk-a8f741117c55-00001-of-00002_research.md` |
| 2 | 262144-295324 | `Docs/researches/chunks/sources/binutils-gdb/gdb/rs6000-tdep.c/chunk-a8f741117c55-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a8f741117c55-00001-of-00002`

## `sources/binutils-gdb/gdb/rs6000-tdep.c` (chunk 1/2)

Partial view of GDB’s PowerPC/RS6000 target layer. This chunk is the architecture glue for register layout, prologue/epilogue analysis, unwinding, displaced stepping, pseudo-register composition, process-record support, breakpoint recognition, and the front half of `rs6000_gdbarch_init`.

**Purpose**
- Implements PowerPC-specific `gdbarch` behavior for many ISA/ABI variants: classic POWER/PowerPC, e500/SPE, AltiVec, VSX, decimal FP, checkpointed/HTM-related register sets, XCOFF/ELF differences, and simulator/register-set interop.
- Converts between raw target state and GDB’s cooked register model, including synthetic registers like `ev*`, `dl*`, `vs*`, `f32+`, and checkpointed variants.
- Provides instruction-level knowledge for stack unwinding, prologue skipping, displaced stepping, reverse execution recording, and trampoline/bigtoc handling.

**Important symbols and configuration**
- Pseudoreg predicates:
  - `IS_SPE_PSEUDOREG`, `IS_DFP_PSEUDOREG`, `IS_V_ALIAS_PSEUDOREG`, `IS_VSX_PSEUDOREG`, `IS_EFP_PSEUDOREG`, `IS_CDFP_PSEUDOREG`, `IS_CVSX_PSEUDOREG`, `IS_CEFP_PSEUDOREG`.
  - These drive naming, typing, read/write behavior, and agent-expression dependency tracking.
- User-visible globals:
  - `powerpc_disassembler_options`
  - `powerpc_soft_float_global`
  - `powerpc_vector_strings`
  - `powerpc_vector_abi_global`, `powerpc_vector_abi_string`
- Per-inferior state:
  - `ppc_inferior_data_key`, `get_ppc_per_inferior` for displaced-step buffer management.
- Core structs:
  - `rs6000_framedata`: decoded prologue facts such as saved GPR/FPR/VR/EV sets, LR/CR offsets, frame size, alloca register, frameless/nosavedpc flags.
  - `ppc_variant`: maps arch/mach pairs to default target descriptions.
  - `rs6000_frame_cache`: cached unwinding state (`base`, `initial_sp`, saved register locations, availability).
- Register/type helpers:
  - `vsx_register_p`, `altivec_register_p`, `spe_register_p`
  - `rs6000_register_name`, `rs6000_pseudo_register_type`
  - `rs6000_convert_register_p`, `ieee_128_float_regnum_adjust`
- Regset marshalling:
  - `ppc_supply_reg`, `ppc_collect_reg`
  - `ppc_supply_gregset/fpregset`, `ppc_collect_gregset/fpregset`
- Prologue/epilogue logic:
  - `rs6000_skip_stack_check`, `skip_prologue`, `rs6000_skip_prologue`, `rs6000_skip_main_prologue`
  - `rs6000_in_function_epilogue_frame_p`, `rs6000_stack_frame_destroyed_p`
- Displaced stepping / atomics:
  - `ppc_displaced_step_copy_insn`, `ppc_displaced_step_fixup`
  - `ppc_displaced_step_prepare/finish/restore_all_in_ptid`
  - `ppc_deal_with_atomic_sequence`
- Unwinding:
  - `rs6000_frame_cache`, `rs6000_frame_unwind`
  - `rs6000_epilogue_frame_cache`, `rs6000_epilogue_frame_unwind`
  - `ppc_dwarf2_frame_init_reg`, `rs6000_dwarf2_reg_to_regnum`, `rs6000_adjust_frame_regnum`
- Record/replay:
  - `ppc_process_record` plus large opcode-specific decoders for opcodes `4/6/19/31/59/60/61/63` and prefixed instructions.
  - Helpers `ppc_record_vsr`, `ppc_record_ACC_fpscr` capture affected raw regs/memory for reverse execution.

**Dependencies visible in this chunk**
- Heavy GDB core integration: `frame`, `regcache`, `regset`, `target`, `inferior`, `infcall`, `record-full`, `target-descriptions`, `user-regs`, `dwarf2/frame`, `trad-frame`, `frame-unwind`, `frame-base`.
- Binary format and ABI parsing: BFD/XCOFF/ELF headers and helpers (`coff`, `xcoff`, `elf/ppc*.h`).
- Simulator integration: `sim-regno.h`, `sim/sim-ppc.h`; `init_sim_regno_table` maps GDB registers to simulator register numbers.
- PowerPC target descriptions are compiled in via generated feature files such as `features/rs6000/powerpc-32.c`, `powerpc-altivec64.c`, `rs6000.c`.

**Integration role**
- This file is the central PowerPC backend implementation for GDB: it defines how the architecture is presented, how registers are named/typed/read/written, how frames are unwound without perfect debug info, how stepping behaves around trampolines/atomic sequences/prefixed instructions, and how reverse execution logs instruction side effects.
- `rs6000_gdbarch_init` begins selecting word size, variant, target description, and feature availability from ELF/XCOFF metadata and `.gnu.attributes` / `.PPC.EMB.apuinfo`.

**Risks / brittle areas**
- Prologue parsing is heuristic and opcode-pattern based. `skip_prologue` hardcodes many compiler-emitted sequences, stack-check probes, PIC stubs, vector saves, e500 patterns, and only tolerates `max_skip_non_prologue_insns = 10`; compiler evolution can silently break unwinding.
- Endianness handling is subtle across regset marshalling and pseudo-register composition:
  - SPE `ev*` combines GPR + upper-half raw reg differently on big vs little endian.
  - VSX/DFP/EFP/chkpt registers split across FPR/VR/VSR-upper storage differently by endianness.
- Displaced stepping intentionally declines some instructions:
  - load-reserve/store-conditional atomic sequences,
  - PC-relative prefixed instructions with `R=1` except safe cases like PNOP.
  This can force fallback behavior and special breakpoint placement.
- Process-record support is massive and manual. The opcode tables are high-maintenance, easy to miss ISA additions in, and warnings indicate unknown instructions degrade reverse execution correctness.
- Some logic depends on runtime availability of auxiliary data or metadata:
  - `AT_DCACHEBSIZE` for `dcbz` recording,
  - minimal symbols for `__eabi` and `@FIX*`,
  - target descriptions and BFD attributes for feature detection.

**Study notes**
- If you need frame-unwind behavior, read this file in three passes:
  1. `rs6000_framedata` + `skip_prologue`
  2. `rs6000_frame_cache` / epilogue cache
  3. DWARF adjustment helpers
- For register-model questions, group by pseudo-family:
  - SPE: `e500_*`
  - DFP: `dfp_*`
  - vector aliases: `v_alias_*`
  - VSX: `vsx_*`
  - EFP: `efp_*`
- For reverse execution, `ppc_process_record` is the dispatcher; each opcode helper documents exactly which registers or memory are logged as modified.
- The included `features/rs6000/*.c` files imply register layouts are target-description-driven first, with this file layering policy and behavior on top.
- This chunk ends mid-`rs6000_gdbarch_init`; feature-availability decisions and final hook registration are not visible here, so conclusions about final architecture assembly should be limited to the setup shown.

### Chunk 2: `chunk-a8f741117c55-00002-of-00002`

## `sources/binutils-gdb/gdb/rs6000-tdep.c` (chunk)

**Purpose**
This chunk is the back half of PowerPC/RS6000 architecture initialization for GDB. It validates target-description register sets, derives ABI choices from ELF metadata and available hardware features, allocates/configures a `gdbarch`, assigns pseudo-register ranges, and registers PowerPC-specific CLI settings and a few instruction-decoding helpers.

**Important symbols / configuration**
- `rs6000_gdbarch_init`: main integration point in this chunk. It:
  - reads XML target-description features via `tdesc_find_feature`;
  - validates numbered registers with `tdesc_numbered_register` / `_choices`;
  - derives presence flags like `have_fpu`, `have_altivec`, `have_vsx`, `have_spe`, `have_htm_*`, `have_pmu`, `have_ppr`, `have_dscr`, `have_tar`;
  - enforces consistency constraints, often by `return NULL` on mismatch.
- ABI/config state derived here:
  - `elf_abi`: inferred from ELF flags or fallback heuristic (`ELFv2` for 64-bit little-endian, else `ELFv1`).
  - `soft_float`: from user setting, ELF attributes, or lack of FPU.
  - `long_double_abi`: from ELF GNU Power attributes when available.
  - `vector_abi`: from ELF attributes or hardware presence; downgraded to generic if requested ABI lacks backing registers.
- `ppc_gdbarch_tdep` fields are populated with concrete register numbers or `-1` when a feature is absent. This includes base GPR/FPR/vector state and checkpointed HTM state.
- Pseudo-register numbering is assigned sequentially from `gdbarch_num_regs (gdbarch)` into `tdep->ppc_ev0_regnum`, `ppc_dl0_regnum`, `ppc_v0_alias_regnum`, `ppc_vsr0_regnum`, `ppc_efpr0_regnum`, and checkpointed analogues.
- Instruction helpers:
  - `read_insn`
  - `ppc_insns_match_pattern`
  - `ppc_insn_d_field`
  - `ppc_insn_ds_field`
  - `ppc_insn_prefix_dform`
- CLI hooks:
  - `set/show powerpc soft-float`
  - `set/show powerpc vector-abi`
  - `set/show powerpc exact-watchpoints`

**Dependencies visible in the chunk**
- GDB architecture framework: `gdbarch_alloc`, `set_gdbarch_*`, `gdbarch_register`, `gdbarch_update_p`, `gdbarch_init_osabi`.
- Target description machinery: `tdesc_*`, `tdesc_use_registers`, `set_tdesc_pseudo_register_*`.
- BFD / ELF metadata: `elf_elfheader`, `bfd_elf_get_obj_attr_int`, `EF_PPC64_ABI`, GNU Power attribute tags.
- Unwinding / frame handling: `dwarf2_append_unwinders`, `dwarf2_frame_set_adjust_regnum`, `frame_unwind_append_unwinder`, `frame_base_append_sniffer`.
- Displaced stepping and breakpoint plumbing: `set_gdbarch_displaced_step_*`, `rs6000_breakpoint::*`.
- Many callbacks defined elsewhere in the file or subsystem, such as pseudo-register accessors, ABI return/push-dummy-call handlers, trampoline/prologue logic, and Ravenscar registration helpers.

**Integration role**
- This code is the binding layer between PowerPC target descriptions / ELF metadata and GDB’s generic architecture model.
- It determines which register files exist, which ABI model GDB should assume, and which architecture callbacks are active.
- The `INIT_GDB_FILE (rs6000_tdep)` block makes the architecture discoverable for both `bfd_arch_rs6000` and `bfd_arch_powerpc`, initializes built-in target descriptions, and exposes user-facing PowerPC tuning commands.

**Risks / edge cases**
- Feature validation is strict: many partially-described or inconsistent target descriptions cause `return NULL`, which can prevent architecture creation entirely.
- The word-size check rejects mismatches between binary and target description; comment explicitly says mixed 32/64 support is not implemented.
- VSX requires both FPU and Altivec; HTM VSX likewise requires HTM FPU and HTM Altivec. Missing prerequisite features hard-fail.
- SPE and Altivec are mutually constrained here (`have_spe || !valid_p` rejects Altivec feature handling in that case).
- ABI fallback heuristics are pragmatic but heuristic; if ELF markers are missing, the guessed ABI may not match unusual environments.
- Pseudo-register counts and base numbers are tightly coupled to feature flags; future additions must preserve numbering consistency, as enforced by `gdb_assert (gdbarch_num_cooked_regs (gdbarch) == cur_reg)`.
- `ppc_insns_match_pattern` intentionally allows “holes” for optional instructions, so consumers must not treat `insns[i]` as contiguous memory order.
- `ppc_insn_prefix_dform` builds a 34-bit signed displacement from a prefixed instruction pair; callers must handle larger-than-16-bit offsets correctly.

**Study notes**
- Read earlier definitions of `ppc_gdbarch_tdep`, register-number constants like `PPC_*_REGNUM`, and pseudo-register handlers to understand how these assigned numbers are consumed.
- The target-description feature names (`org.gnu.gdb.power.*`) are central; corresponding XML descriptions determine which branches here execute.
- The ELF attribute decoding is a key ABI bridge worth tracing if studying cross-debugging behavior.
- The instruction helpers at the end are small but reusable utilities for prologue/trampoline/pattern matching logic elsewhere in the backend.
