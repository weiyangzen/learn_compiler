# Research: sources/binutils-gdb/sim/common/sim-core.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-core.h`
- Purpose: public interface and core data structures for simulator memory mapping and target-memory access.
- Important symbols: `sim_core_signals`, `SIM_CORE_SIGNAL_FN`, `sim_core_mapping`, `sim_core_common`, `sim_core`, `sim_cpu_core`, attach/detach APIs, variable-size buffer APIs, XOR-mode APIs, address translation, and generated fixed-size read/write declarations.
- Dependencies/integration: uses simulator core types (`SIM_DESC`, `sim_cpu`, `sim_cia`, `transfer_type`, `address_word`) and compile-time widths like `WITH_XOR_ENDIAN`.
- Risks: comments document strong preconditions around alignment and address wrapping; caller-visible structures expose internal layout and ordering assumptions.
- Study notes: fixed-size accessors distinguish `aligned`, `unaligned`, and `misaligned` behavior and are meant to be the hot path for instruction implementations.
