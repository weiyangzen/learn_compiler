# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_seq.h

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_seq.h`
- Purpose: minimal public interface for sequencer support plus firmware file header layout.
- Important symbols: vector counts (`CSEQ_NUM_VECS`, `LSEQ_NUM_VECS`), firmware filename/version major, packed `sequencer_file_header`, exported entry points `asd_init_seqs()`, `asd_start_seqs()`, `asd_release_firmware()`, `asd_update_port_links()`.
- Dependencies: kernel build context and driver-local `asd_ha_struct` / `asd_phy`.
- Integration role: defines the loader contract between the sequencer blob and driver, especially offsets/sizes and idle-loop/mode2 entry addresses.
- Risks: header layout is part of the firmware binary ABI; changing field sizes/order would break runtime loading.
- Study notes: pair this with `asd_request_firmware()` in `aic94xx_seq.c` to understand how each header field is consumed.
