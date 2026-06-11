# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman.h

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman.h`
Public FMan core header exposing frame descriptor status bits, common enums/structs, DT/runtime object layout, and the API surface used by MAC and port drivers.

Important symbols/configuration:
- FD command/error/status macros (`FM_FD_CMD_*`, `FM_FD_ERR_*`) describe ABI-visible frame metadata.
- Core enums: `fman_port_type`, `fman_exceptions`, `fman_event_modules`, `fman_intr_type`, `fman_inter_module_event`.
- Shared structs: `fman_rev_info`, `fman_prs_result`, `fman_buffer_prefix_content`, buffer pool descriptors, `fman_dts_params`, `fman_port_init_params`, and the central `struct fman`.
- Callback typedefs: `fman_exceptions_cb`, `fman_bus_error_cb`.

Dependencies/integration:
- Included by MAC-specific drivers and any code configuring ports or consuming FMan services.
- `struct fman` embeds register pointers, interrupt callback slots, MURAM/KeyGen handles, LIODN bookkeeping, and DT-derived resources.

Risks / study notes:
- This header exposes a large mutable internal object (`struct fman`) rather than a strict opaque handle, so callers are tightly coupled to driver internals.
- Many function contracts depend on init state but that state machine is not encoded in types; callers must respect comments and sequencing from `fman.c`.
- Useful map when studying other files: this header tells you which fields are owned by FMan core versus per-MAC drivers.
