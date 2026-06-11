## `sources/binutils-gdb/sim/or1k/model.c`

Purpose: machine-generated CGEN model glue for the OpenRISC `or1k32bf` simulator. It wires instruction IDs to per-insn profiling/model handlers, model timing tables, CPU/model initialization, and `SIM_MACH` descriptors for two machine variants: `or32`/`or1200` and `or32nd`/`or1200nd`.

Important symbols/configuration:
- `#if WITH_PROFILE_MODEL_P` gates almost all timing/model code.
- Hundreds of `model_or1200_*` and `model_or1200nd_*` handlers all follow the same pattern: unpack `ARGBUF`, read `IDESC`, call `or1k32bf_model_or1200_u_exec` or `or1k32bf_model_or1200nd_u_exec`, and return accumulated cycles.
- `or1200_timing[]` and `or1200nd_timing[]` map `OR1K32BF_INSN_*` enum values to handlers and a single execution unit entry (`UNIT_OR1200_U_EXEC` / `UNIT_OR1200ND_U_EXEC`) with uniform `1,1` timing data.
- `or1200_model_init` / `or1200nd_model_init` allocate per-model data with `zalloc`.
- `or32_models[]`, `or32nd_models[]`, `or32_mach`, `or32nd_mach` register the machine/model names, CPU init hooks, and timing tables.
- `WITH_FAST` selects `or1k32bf_engine_run_fast` vs `or1k32bf_engine_run_full`; `WITH_SCACHE` affects implementation property sizing.

Dependencies/integration role:
- Depends on `sim-main.h` for simulator types/macros and on externally defined execution/model helpers such as `or1k32bf_model_or1200_u_exec`, `or1k32bf_init_idesc_table`, register/PC accessors, and engine entry points.
- `or1k32bf_prepare_run` lazily initializes the instruction descriptor table before execution.
- This file is the registration layer that makes the generated ISA description usable by the generic simulator framework.

Risks:
- It is explicitly machine-generated; manual edits are likely to be overwritten.
- Nearly all handlers are boilerplate wrappers, so behavior differences live elsewhere; debugging timing issues here usually means tracing the called `*_u_exec` helpers.
- Timing tables shown are flat and uniform; if realistic pipeline timing is expected, the current tables do not express it.
- Any mismatch between `OR1K32BF_INSN_*` enums, `ARGBUF` field formats, and timing table order would be hard to spot because of the volume of repeated code.

Study notes:
- Focus on the bottom-half integration points: `SIM_MODEL`, `SIM_MACH`, `prepare_run`, and the `*_timing[]` tables.
- For behavior, the real work is not in the wrapper functions; it is in the referenced `or1k32bf_model_or1200*_u_exec` implementations and generated instruction descriptor data.

## `sources/binutils-gdb/sim/or1k/or1k-sim.h`

Purpose: public simulator support header for the OpenRISC backend. It defines register numbering conventions, nop codes, SPR addressing helpers, simulator-private CPU state, and prototypes for runtime/model helper functions.

Important symbols/configuration:
- GDB-visible register numbers: `PPC_REGNUM` 32, `PC_REGNUM` 33, `SR_REGNUM` 34.
- NOP opcode meanings for `l.nop`, including `NOP_EXIT`, `NOP_REPORT`, `NOP_PUTC`, `NOP_EXIT_SILENT`, plus several codes that may be recognized elsewhere.
- SPR layout helpers:
  - `NUM_SPR 0x20000`
  - `SPR_GROUP_SHIFT 11`
  - `SPR_GROUP_FIRST(group)` and `SPR_ADDR(group,index)` for encoded SPR addresses.
- `GETTWI`/`SETTWI` alias typed word access helpers to CGEN memory macros.
- `struct or1k_sim_cpu` stores:
  - `or1k_misc_profile`
  - raw `spr[NUM_SPR]`
  - delay-slot state bits `next_delay_slot` and `delay_slot`
  - conditional `OR1K32BF_CPU_DATA cpu_data` behind `#ifdef WANT_CPU_OR1K32BF`

Dependencies/integration role:
- Includes `symcat.h`; relies heavily on simulator-wide types/macros such as `SIM_DESC`, `sim_cpu`, `USI`, `UWI`, `BI`, `SEM_PC`, `IDESC`, `CGEN_FPU`.
- Exposes the entry points implemented in `or1k.c` and model support implemented/generated elsewhere.
- The CPU-arch-data layout defined here is the backing store used by accessor macros like `OR1K_SIM_CPU(cpu)`.

Risks:
- The comment warns that conditional struct members depend on `WANT_CPU_*` defines; code that assumes a stable layout across translation units could break.
- `spr[NUM_SPR]` is large and raw; accesses need external bounds and semantic discipline.
- The header advertises more nop codes than the visible runtime implementation handles.
- Raw SPR helpers and field helpers expose low-level mutation paths that bypass higher-level validation.

Study notes:
- This header is the contract between generated CPU code and handwritten simulator support.
- The most important conceptual pieces are the raw SPR array, delay-slot flags, and the function prototypes that bridge generated semantics with handwritten runtime behavior.

## `sources/binutils-gdb/sim/or1k/or1k.c`

Purpose: handwritten OpenRISC simulator runtime support. It implements register fetch/store hooks, CPU initialization, delay-slot tracking, raw SPR access, `l.nop` behavior, endian-sensitive load/store address formation, and helper ops like `ff1`/`fl1`.

Important symbols/configuration:
- `#define WANT_CPU_OR1K32BF` and `#define WANT_CPU` ensure CPU-specific generated fields/macros are visible before including `sim-main.h`.
- `or1k32bf_fetch_register` / `or1k32bf_store_register` map GDB register numbers to 32 GPRs plus PPC/PC/SR using generated `GET_H_*` / `SET_H_*` accessors.
- `or1k32bf_model_or1200_u_exec`, `or1k32bf_model_or1200nd_u_exec`, `or1k32bf_model_insn_before`, and `or1k32bf_model_insn_after` are currently stubs; both model exec helpers return `-1`.
- Raw SPR helpers:
  - `or1k32bf_h_spr_get_raw`
  - `or1k32bf_h_spr_set_raw`
  - `or1k32bf_h_spr_field_get_raw`
  - `or1k32bf_h_spr_field_set_raw`
- `or1k_cpu_init` sets config registers, warns on unsupported feature bits via `CHECK_SPR_FIELD`, initializes FPU support, forces supported bits (`UPR[UP]`, `CPUCFGR[OF32S]`), initializes SR/FPCSR, and sets a single-core identity.
- `or1k32bf_insn_before` / `or1k32bf_insn_after` maintain delay-slot state and reject instructions marked `CGEN_INSN_NOT_IN_DELAY_SLOT` when executed in a delay slot. `CPUCFGR_ND` disables delay-slot scheduling.
- `or1k32bf_nop` implements only `NOP_NOP`, `NOP_EXIT`, `NOP_EXIT_SILENT`, `NOP_REPORT`, and `NOP_PUTC`.
- `or1k32bf_make_load_store_addr` adjusts byte/halfword addresses under little-endian mode by XORing low address bits.
- `or1k32bf_ff1` and `or1k32bf_fl1` implement first/last-set-bit search with 1-based return values, `0` when no bits are set.

Dependencies/integration role:
- Built on CGEN/sim infrastructure: `sim-main.h`, `cgen-ops.h`, `cgen-mem.h`, `cpuall.h`, `CGEN_ATTR_*`, `cgen_init_accurate_fpu`, and simulator I/O/halt APIs.
- This is the handwritten semantics support layer that generated instruction execution code calls into for architecture-specific side effects and utility operations.

Risks:
- `fetch_register` and `store_register` ignore `len` and always operate on `sizeof(WI)`; callers must match expected word size.
- Model/profiling support is effectively unimplemented in this file; returning `-1` from model exec hooks may produce placeholder or invalid cycle accounting depending on caller behavior.
- Several nop codes declared in the header are not handled here and fall through to warnings.
- `or1k32bf_h_spr_field_set_raw` does not assert `addr < NUM_SPR`, unlike the raw getter/setter.
- Delay-slot correctness depends on instruction attributes (`CGEN_INSN_DELAYED_CTI`, `CGEN_INSN_NOT_IN_DELAY_SLOT`) supplied elsewhere.
- Endianness handling for subword accesses is compact but subtle; bugs here would affect all byte/halfword memory semantics.

Study notes:
- The code is mostly glue around generated register/SPR access macros; understanding those macros is necessary to follow the real architectural state updates.
- The highest-value paths to read are `or1k_cpu_init`, `or1k32bf_insn_before/after`, `or1k32bf_nop`, and `or1k32bf_make_load_store_addr`, since they encode the main handwritten architectural policy.
