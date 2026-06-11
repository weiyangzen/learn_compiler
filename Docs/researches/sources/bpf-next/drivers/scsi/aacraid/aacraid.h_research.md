# Research: sources/bpf-next/drivers/scsi/aacraid/aacraid.h

Source group: `group-003170-9b1cfc5cfb95`
Grouped report: `Docs/researches/groups/group-003170-9b1cfc5cfb95_research.md`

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
