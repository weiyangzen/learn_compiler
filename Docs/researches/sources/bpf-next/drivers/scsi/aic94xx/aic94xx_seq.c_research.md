# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_seq.c

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_seq.c`
- Purpose: loads sequencer firmware, downloads/verifies central/link sequencer microcode, initializes sequencer scratch/CIO/DDB/SCB memory, and starts runtime sequencers.
- Important symbols: global firmware state (`sequencer_fw`, `cseq_vecs`, `lseq_vecs`, `cseq_code`, `lseq_code`), pause/unpause helpers, `asd_download_seq()`, `asd_request_firmware()`, `asd_init_seqs()`, `asd_start_seqs()`, and `asd_update_port_links()`.
- Dependencies: Linux firmware API, PCI naming/logging, DMA-coherent allocation helpers, many register macros from `aic94xx_reg.h`, host profile fields populated by SDS/flash parsing, and sequencer memory helpers like `asd_scbsite_write_*`/`asd_ddbsite_write_*`.
- Integration role: this is the transition from static hardware profile into runnable firmware state. It consumes enabled PHY masks/SAS addresses and programs both code RAM and large swaths of scratch/register state expected by the embedded sequencers.
- Risks: extensive hardware magic values and register choreography; many init paths assume enabled PHYs and precomputed limits are sane; firmware checksum/version validation is narrow and any malformed offsets could misindex the firmware blob; global static firmware/code pointers mean shared process-wide state across adapters.
- Study notes: the file splits cleanly into four phases: pause/unpause, code download/verification, scratch/register init, then firmware file parsing. `asd_seq_setup_seqs()` is the key hub for initialization order, and `asd_update_port_links()` is the main steady-state mutator after startup.
