# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_main.h

Source group: `group-003181-136186e18407`
Grouped report: `Docs/researches/groups/group-003181-136186e18407_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be_main.h`
This header defines the driver’s constants, core state structures, bitfield layout pseudo-structs, queue/ring abstractions, and logging/state macros used by the main and management code.

- Purpose:
  it is the contract for the driver’s internal ABI: controller geometry, DMA descriptor shapes, connection/task objects, async PDU state, and WRB/CQE/EQE bit layouts.
- Important symbols/configuration:
  `DRV_NAME`, `BUILD_STR`, vendor/device IDs, queue limits like `BE2_IO_DEPTH`, `BEISCSI_CMD_PER_LUN`, `BEISCSI_SGLIST_ELEMENTS`, `BEISCSI_MAX_NUM_CPUS`.
  Memory descriptor enum `be_mem_enum` drives the staged DMA allocator in `be_main.c`.
  State bits on `beiscsi_hba.state` define online/error/boot/UE/TPE handling.
- Key structs:
  `beiscsi_hba` is the top-level device object.
  `hwi_wrb_context`, `wrb_handle`, `sgl_handle` manage submission resources.
  `beiscsi_conn`, `beiscsi_session`, `beiscsi_io_task` are the libiscsi-private per-object payloads.
  `hd_async_context` and related types implement async/default-PDU buffering and reassembly.
- Hardware layout helpers:
  the many `amap_*` pseudo-structs encode firmware bitfield layouts for WRBs, SGEs, CQEs, PDUs, and target-context updates; code elsewhere indexes fields using `AMAP_GET_BITS`/`AMAP_SET_BITS`.
- Dependencies:
  kernel PCI/network/SCSI/libiscsi headers plus local `be.h`.
- Integration role:
  this file lets the C sources manipulate firmware-defined binary formats without C bitfields, and centralizes shared geometry/macros across the driver.
- Risks and study notes:
  many macros capture `phba` or `pasync_ctx` implicitly (`BE_SET_CID_TO_CRI`, `BE_GET_ASYNC_CRI_FROM_CID`, `ISCSI_GET_PDU_TEMPLATE_ADDRESS`), so call-site context matters.
  Some fixed-size arrays are capped at `BE_MAX_SESSION`/`MAX_CPUS`; any firmware scale change would require coordinated updates here first.
  The pseudo-amap layout definitions are ABI-critical; treat them as hardware interface, not refactoring fodder.
