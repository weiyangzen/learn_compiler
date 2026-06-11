# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi.h

Source group: `group-002646-60131ea31efe`
Grouped report: `Docs/researches/groups/group-002646-60131ea31efe_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi.h`

- Purpose: public Siena MCDI interface definition. It declares protocol state/mode/data structures, exported RPC and helper APIs, conditional hwmon/MTD hooks, and the macro layer used to pack/unpack MCDI request/response buffers safely.
- Important symbols/configuration:
  - State machine: `enum efx_mcdi_state` with `QUIESCENT`, `RUNNING_SYNC`, `RUNNING_ASYNC`, `PROXY_WAIT`, `COMPLETED`.
  - Completion strategy: `enum efx_mcdi_mode` with `POLL`, `EVENTS`, `FAIL`.
  - Protocol context: `struct efx_mcdi_iface`; driver-owned aggregate: `struct efx_mcdi_data`.
  - Optional feature structs: `struct efx_mcdi_mon`, `struct efx_mcdi_mtd_partition`.
  - Inline accessors: `efx_mcdi()`, `efx_mcdi_mon()`.
  - Buffer helpers/macros: `MCDI_DECLARE_BUF`, `MCDI_PTR`, `MCDI_{BYTE,WORD,DWORD,QWORD}`, array accessors, field extractors, capability helpers.
  - Exported entry points for init/fini, sync/async RPC, mode switching, event processing, board/NVRAM/WoL/reset helpers, and conditional monitor/MTD operations.
- Dependencies:
  - Depends on many `MC_CMD_*` constants/offsets/bitfields from `mcdi_pcol.h`.
  - Depends on driver-local types such as `efx_nic`, `efx_buffer`, `efx_mtd_partition`, `efx_dword_t`, `efx_qword_t`, and reset enums.
  - Optional declarations are gated by `CONFIG_SFC_SIENA_MCDI_MON` and `CONFIG_SFC_SIENA_MTD`.
- Integration role:
  - This header is the ABI-like contract between MCDI transport/users and the rest of the Siena driver.
  - The macros abstract the shared-memory wire format, including the “32-bit at a time” Siena requirement and compile-time alignment checking.
  - The `efx_mcdi_iface` layout explains what `mcdi.c` mutates and what other modules may inspect indirectly.
- Risks:
  - The macro layer is powerful but fragile: wrong field names or length assumptions become hard-to-debug compile-time or wire-format failures.
  - `MCDI_FIELD`/array helpers assume specific alignment and packing from protocol definitions; changes in generated protocol constants would propagate widely.
  - `struct efx_mcdi_iface` is concurrency-sensitive shared state, so field semantics must stay aligned with the implementation in `mcdi.c`.
- Study notes:
  - Treat this file as the map for reading `mcdi.c`: state/mode enums and `efx_mcdi_iface` fields explain almost every synchronization decision there.
  - The buffer macros are central to all command wrappers; understanding them makes the many `MCDI_SET_*` / `MCDI_DWORD` sites straightforward.
