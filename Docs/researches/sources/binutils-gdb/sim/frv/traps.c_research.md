# Research: sources/binutils-gdb/sim/frv/traps.c

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/frv/traps.c`
- Purpose: FR-V trap/exception handling, syscall bridging, halt cleanup, and non-excepting/media exception bookkeeping.
- Important symbols/config: `sim_engine_invalid_insn` queues `FRV_ILLEGAL_INSTRUCTION`; `frv_core_signal` maps unaligned accesses to different interrupts depending on `bfd_mach_fr400/fr450`; `frv_itrap`, `frv_mtrap`, `frv_break`, and `frv_rett` implement architected trap instructions and return semantics.
- Dependencies: generic sim engine/halt/signal APIs, host syscall callback layer (`cb_syscall`, `cb_target_to_host_syscall`), BFD line lookup for optional trap register dumps, FR-V register/cache/interrupt helpers, and FPU status definitions from `sim-fpu.h`.
- Integration role: this is the execution-side policy layer above CGEN semantics. It translates hardware events into queued FR-V interrupts, invalidates caches on stop/syscall writes, synchronizes host syscalls with simulated memory, and manages NE/NESR/NEEAR bookkeeping for “non-excepting” loads/stores.
- Risks: behavior is highly machine-specific (`mach` checks for FR400/450/550/full FRV) and easy to regress; NE/NESR logic depends on register implementation bits and can abort if no NESR slot exists; trap dump code uses fixed-size buffers with manual length management; many helpers mutate architectural state indirectly through queued writes.
- Study notes: focus on `frvbf_check_non_excepting_load`, `frvbf_check_recovering_store`, `frvbf_commit`, and `frvbf_fpu_error` for the most architecture-specific behavior. These routines reveal how deferred exceptions and recovery are modeled.
