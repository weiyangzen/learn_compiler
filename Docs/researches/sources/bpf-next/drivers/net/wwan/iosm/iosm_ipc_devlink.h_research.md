# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_devlink.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_devlink.h`
- Purpose: declares devlink-facing flash/coredump data model for the IOSM modem path, including firmware image header layout, coredump region bookkeeping, and the devlink SIO channel state.
- Important symbols: `IOSM_DEVLINK_MAGIC_HEADER`, `struct iosm_devlink_image` (packed on-wire FLS header), `struct iosm_devlink` (ties devlink, PCIe, flash params, EBL context, coredump regions), `enum iosm_rpsi_cmd_code`, `enum iosm_flash_comp_type`.
- Dependencies/integration: depends on kernel `devlink` plus internal `iosm_ipc_imem`, `iosm_ipc_imem_ops`, and `iosm_ipc_pcie`; its structs are consumed directly by flash/bootstrap code and IMEM devlink open/read/write helpers.
- Risks/study notes: constants encode protocol ABI and file format assumptions; `IOSM_DEVLINK_HDR_SIZE` must stay consistent with packed struct layout, and coredump region counts/sizes are hard-coded, so this header is the anchor for any flashing or coredump compatibility review.
