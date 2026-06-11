## `sources/bpf-next/drivers/scsi/aacraid/aachba.c`

- Purpose: main SCSI/HBA I/O path for `aacraid`; translates Linux `scsi_cmnd` requests into AAC firmware FIBs, emulates common logical-volume SCSI commands, probes containers, and manages native-HBA vs passthrough device flows.
- Important symbols/config:
  - Module params shape behavior: `nondasd`, `aac_cache`, `dacmode`, `aac_commit`, `aac_msi`, `aac_convert_sgl`, `expose_physicals`, `aac_wwn`, reset/check/update intervals.
  - Container discovery/status: `aac_get_config_status()`, `aac_get_containers()`, `aac_probe_container()`, `_aac_probe_container{1,2}()`.
  - Logical I/O builders/senders: `aac_read*()`, `aac_write*()`, `aac_build_sg*()`, `aac_convert_sgraw2()`, `io_callback()`.
  - Passthrough/native HBA: `aac_scsi_common()`, `aac_scsi_{32,64,32_64}()`, `aac_construct_hbacmd()`, `aac_adapter_hba()`, `aac_srb_callback()`, `aac_hba_callback()`.
  - Inquiry/VPD emulation: `setinqstr()`, `aac_get_container_name()`, `aac_get_container_serial()`, `build_vpd83_type3()`.
- Dependencies visible here: heavy use of `aacraid.h` FIB/message structs and adapter ops macros, Linux SCSI midlayer (`scsi_done`, SG helpers, DMA map/unmap), firmware command IDs (`ContainerCommand`, `ScsiPortCommand*`, HBA IU types), and per-command private state via `aac_priv()`.
- Integration role:
  - `aac_get_adapter_info()` programs `dev->a_ops.{adapter_bounds,adapter_read,adapter_write,adapter_scsi}` and host SG/max-sector limits based on firmware options, DMA width, raw-I/O support, and quirks.
  - `aac_scsi_cmd()` is the dispatch hub: container commands are emulated or routed to read/write FIBs; physical devices go to SRB passthrough or native HBA depending on `hba_map`.
  - SAFW helpers (`aac_setup_safw_adapter()`, CISS identify/report-luns path) populate `hba_map` and queue-depth limits for native raw targets.
- Risks:
  - Many async completion paths rely on `aac_valid_context()` and `aac_priv()->owner`; ownership/state bugs would surface as use-after-free or lost completion.
  - SG conversion in `aac_build_sgraw2()` is nontrivial and firmware-format-specific; off-by-one or conformability mistakes would corrupt raw I/O.
  - Several routines busy-wait by `schedule()` on synthetic `scsi_cmnd` objects during probing; correctness depends on callback clearing `scsicmd->device`.
  - Sense/VPD data is partly synthetic; behavior may diverge from strict SCSI expectations, especially for unsupported pages and array metadata-derived serials.
- Study notes:
  - Read in order: `aac_get_adapter_info()` -> `aac_scsi_cmd()` -> `aac_read()/aac_write()` -> `aac_build_sg*()` -> completion callbacks.
  - Distinguish three transport styles: container block I/O, SRB passthrough, and native HBA IU requests.
  - Note the firmware capability gates: `AAC_OPT_*`, `AAC_OPTION_*`, `dev->sa_firmware`, `dev->raw_io_interface`, `dev->dac_support`.

## `sources/bpf-next/drivers/scsi/aacraid/aacraid.h`

- Purpose: central ABI/control header for the driver; defines firmware command IDs, FIB/queue layouts, transport structs, adapter/device state, ioctl payloads, and helper macros used across the driver.
- Important symbols/config:
  - Transport/firmware primitives: `struct aac_fibhdr`, `struct hw_fib`, `struct fib`, `aac_fib_send()`, `aac_hba_send()`, `fib_data()`, `fib_callback`.
  - Adapter state: `struct aac_dev`, `struct adapter_ops`, `struct aac_hba_map_info`, `struct fsa_dev_info`, `struct aac_cmd_priv`.
  - Queue/comm definitions: queue counts/sizes, `struct aac_queue`, `struct aac_queue_block`, `union aac_init`, `AAC_COMM_*`, `AAC_OPT_*`, `INITFLAGS_*`.
  - I/O payload structs: `aac_read{,64}`, `aac_write{,64}`, `aac_raw_io{,2}`, `aac_srb`, `aac_hba_cmd_req`, `aac_hba_resp`, SG element/map variants.
  - User ABI: `FSACTL_*` ioctl numbers, `struct aac_query_disk`, `aac_delete_disk`, `fib_ioctl`, `aac_hba_info`.
- Dependencies visible here: Linux PCI/SCSI types, DMA-addressed packed firmware structs, kernel workqueues/completions/spinlocks, and endian helpers embedded into all on-wire/on-firmware fields.
- Integration role:
  - Encodes the contract between Linux driver code and AAC firmware, including old FIB-based container/SRB commands and newer native-HBA IU formats.
  - Exposes cross-file hooks for init, interrupt, reset, scanning, container probing, and ioctl paths.
  - Provides the per-command ownership model (`AAC_OWNER_*`) used by async completion and reset/error-handling logic.
- Risks:
  - Layout-sensitive structs are effectively firmware ABI; field order/size/packing changes would break hardware communication.
  - Mixed CPU-endian vs little-endian fields are pervasive; misuse is easy, especially in ioctl/user-copy code.
  - Some flexible-array and size assumptions are subtle (`sg[]`, `rrq[]`, `cmd_bytes`); callers must compute exact FIB/native sizes.
- Study notes:
  - Treat this file as the reference map before reading implementation files.
  - Keep separate the legacy FIB container/SRB path and the native HBA IU path; both coexist in the same driver state.
  - The macros around `dev->a_ops` show where platform-specific transport code plugs into generic SCSI logic.

## `sources/bpf-next/drivers/scsi/aacraid/commctrl.c`

- Purpose: userspace control/management entry points; implements ioctl handling for raw FIB submission, adapter-event FIB contexts, raw SRB passthrough, PCI/HBA info queries, and reset requests.
- Important symbols/config:
  - `aac_do_ioctl()` is the top-level dispatcher; it serializes calls with `dev->ioctl_mutex` and lets `aac_dev_ioctl()` handle disk/container-specific ioctls first.
  - FIB user path: `ioctl_send_fib()` copies a user-supplied `hw_fib`, optionally reallocates a larger coherent buffer when user size exceeds negotiated `max_fib_size`, sends it, and copies the reply back.
  - Adapter event context lifecycle: `open_getadapter_fib()`, `next_getadapter_fib()`, `close_getadapter_fib()`, `aac_close_fib_context()`.
  - Raw passthrough: `aac_send_raw_srb()` accepts `user_aac_srb`, maps user SG buffers into DMA, chooses native HBA or legacy SRB submission, and returns an `aac_srb_reply`.
- Dependencies visible here: `aac_fib_alloc/free/init/send/complete`, `aac_hba_send`, `aac_reset_adapter`, kernel compat syscall handling, DMA mapping, user-copy helpers, and `dev->hba_map` device typing.
- Integration role:
  - Bridges management tools/userspace utilities to the same firmware transport used by kernel I/O paths.
  - Reuses native-HBA request format for raw passthrough when the target is `AAC_DEVTYPE_NATIVE_RAW`; otherwise falls back to `ScsiPortCommand{,64}`.
  - Maintains asynchronous adapter-initiated FIB delivery through per-user `aac_fib_context` queues.
- Risks:
  - This is a privileged attack surface; only some commands are capability-gated (`CAP_SYS_ADMIN` in raw SRB path), and malformed sizes/SG layouts are explicitly handled but remain high-risk.
  - `close_getadapter_fib()` walks `dev->fib_list` before taking `fib_lock`, so list traversal concurrency is a point to inspect.
  - Dynamic replacement of `fibptr->hw_fib_va` in `ioctl_send_fib()` depends on careful cleanup ordering.
  - Raw SRB path allocates and DMA-maps per-SG kernel buffers copied from userspace; mistakes here can leak, overrun, or misreport transfer lengths.
- Study notes:
  - Follow `aac_do_ioctl()` first, then the two main branches: FIB submission and raw SRB submission.
  - Compare native-HBA reply synthesis in `aac_send_raw_srb()` with kernel completion handling in `aachba.c`; they are intentionally parallel but not identical.
  - The event-context path explains how adapter-initiated FIBs reach userspace consumers.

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
