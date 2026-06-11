# Research: sources/bpf-next/drivers/scsi/aacraid/aachba.c

Source group: `group-003170-9b1cfc5cfb95`
Grouped report: `Docs/researches/groups/group-003170-9b1cfc5cfb95_research.md`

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
