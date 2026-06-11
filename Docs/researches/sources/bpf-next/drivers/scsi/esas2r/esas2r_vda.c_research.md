# Research: sources/bpf-next/drivers/scsi/esas2r/esas2r_vda.c

Source group: `group-003200-4b097870b141`
Grouped report: `Docs/researches/groups/group-003200-4b097870b141_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/esas2r_vda.c`
- Purpose: builds and completes VDA firmware requests, including ioctl translation for flash, CLI, management, config, and version-query operations.
- Important symbols: `esas2r_vdaioctl_versions[]`; request builders `esas2r_build_flash_req`, `esas2r_build_mgt_req`, `esas2r_build_ae_req`, `esas2r_build_ioctl_req`, `esas2r_build_cfg_req`; core ioctl path `esas2r_process_vda_ioctl`; completion handler `esas2r_complete_vda_ioctl`; helper `clear_vda_request`.
- Dependencies: driver request structure layout (`rq->vrq`, `rq->vrq_md`, `rq->data_buf`), SG builder `esas2r_build_sg_list`, endian conversion helpers `esas2r_nuxi_mgt_data`/`esas2r_nuxi_cfg_data`, and many VDA ABI structs/constants.
- Integration role: this is the firmware-facing serializer for VDA control commands. `esas2r_ioctl.c` feeds it through `esas2r_read_vda()`, and async event setup uses `esas2r_build_ae_req()`.
- Risks: management ioctl handling has special-case payload layout logic and offset rewrites, so it is easy to break if ABI structs change; several command classes reject mixed `data_length` combinations, meaning userspace must match the exact expected framing.
- Study notes: separate “ioctl translation” from “raw request builders.” The file mostly prepares `rq->vrq` plus SG offsets, then relies on common submission/completion infrastructure.
