# Research: sources/bpf-next/drivers/scsi/aacraid/comminit.c

Source group: `group-003170-9b1cfc5cfb95`
Grouped report: `Docs/researches/groups/group-003170-9b1cfc5cfb95_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/comminit.c`

- Purpose: communication-layer initialization/shutdown; allocates shared DMA comm regions, builds queue structures, negotiates firmware transport mode/capabilities, and prepares adapter runtime state.
- Important symbols/config:
  - `aac_init_adapter()` is the main entry: queries `GET_ADAPTER_PROPERTIES` and `GET_COMM_PREFERRED_SETTINGS`, selects comm mode (`AAC_COMM_PRODUCER`, `MESSAGE`, `TYPE1/2/3`), sizes FIB/SG limits, configures MSI-X policy, allocates queues, and initializes FIB bookkeeping.
  - `aac_alloc_comm()` lays out a single coherent DMA block containing adapter FIB space, host RRQ(s), `union aac_init`, queue headers/entries, and printf buffer; its behavior varies significantly by comm type and `sa_firmware`.
  - Queue setup: `aac_comm_init()` and `aac_queue_init()` construct the eight host/adapter command/response queues and shared lock relationships.
  - Shutdown path: `aac_send_shutdown()` waits for firmware-owned SCSI I/O to drain, issues `VM_CloseAll`, and may force INTx on SRC devices.
- Dependencies visible here: adapter sync ops (`aac_adapter_sync_cmd`), device-register helpers for SRC/MSI-X mode switching, DMA coherent allocation, FIB setup/teardown helpers, SCSI host limits, and the queue/FIB structs from `aacraid.h`.
- Integration role:
  - Establishes the negotiated runtime contract that later code in `aachba.c` depends on: `max_fib_size`, `sg_tablesize`, `raw_io_interface`, `raw_io_64`, `sa_firmware`, `soft_reset_support`, MSI-X vector geometry.
  - Connects generic host-side queues/FIB management to platform-specific transport operations provided through `dev->a_ops`.
  - Shapes later I/O limits by updating `Scsi_Host` fields such as `can_queue`, `sg_tablesize`, and `max_sectors`.
- Risks:
  - Memory layout in `aac_alloc_comm()` is firmware-visible ABI; incorrect offsets or size calculations would break bootstrapping.
  - Capability negotiation mixes multiple firmware generations and comm types; fallback behavior is intricate and easy to regress.
  - Interrupt-mode transitions (`MSI-X` to `INTx`) and vector sizing are device-specific and tied to SRC/SA quirks.
  - Shutdown correctness depends on `aac_priv(cmd)->owner == AAC_OWNER_FIRMWARE`; commands misclassified elsewhere may evade drain logic.
- Study notes:
  - Read `aac_init_adapter()` as the state-machine entry for the whole driver.
  - Track how firmware-reported option bits map to booleans on `struct aac_dev`; those booleans drive later I/O path selection.
  - The comm-region layout here is the foundation for understanding later queue delivery and completion code.
