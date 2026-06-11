# Research: sources/binutils-gdb/sim/or1k/or1k.c

Source group: `group-000634-4e6a7cffcf5f`
Grouped report: `Docs/researches/groups/group-000634-4e6a7cffcf5f_research.md`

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
