# Research: sources/bpf-next/drivers/scsi/nsp32.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/nsp32.c`
- **Purpose:** Main PCI/CardBus low-level SCSI HBA driver for NinjaSCSI-32Bi/UDE. It owns PCI matching, host registration, EEPROM parsing, synchronous negotiation (SDTR), scatter/gather DMA setup, interrupt handling, reset/error paths, and `/proc` info reporting.
- **Important symbols/config:** `nsp32_pci_table`, `nsp32_template`, module params `trans_mode`, `auto_param`, `disc_priv`, sync tables `nsp32_sync_table_*`, DMA-backed `nsp32_autoparam`, and the main state machine helpers such as `nsp32_queuecommand_lck`, `do_nsp32_isr`, `nsp32_msgin_occur`, `nsp32_busfree_occur`, `nsp32_analyze_sdtr`, `nsp32_detect`, `nsp32_probe`.
- **Dependencies/integration:** Built on Linux PCI, DMA, and SCSI midlayer APIs; register access comes from `nsp32_io.h`, layout/constants from `nsp32.h`, and optional debug helpers from `nsp32_debug.c`. It registers a `pci_driver`, allocates a `Scsi_Host`, then exposes queuecommand/EH hooks to the SCSI core.
- **Risks:** `nsp32_data_base` is a global probe/detect scratch object, so multi-adapter behavior looks fragile. `NSP32_TRANSFER_MMIO/PIO` exist but effective operation is bus-master-centric, with some PIO paths stubbed/commented out. `nsp32_setup_sg_table()` does not visibly set `cur_lunt->sg_num`, while later recovery code uses it. `nsp32_adjust_busfree()` updates `data->cur_entry`, but `RESTORE_POINTERS` rebuilds `SGT_ADR` from `cur_lunt->cur_entry`, suggesting split state. `nsp32_msgin_occur()` comments say “use DATA_WITH_ACK” but reads `SCSI_DATA_IN`.
- **Study notes:** The core execution model is “program AutoSCSI sequencer, then repair corner cases in IRQ context.” Read in this order: probe/detect/init, queuecommand/selection, interrupt dispatcher, message/busfree handlers, then SDTR negotiation and EEPROM readers.
