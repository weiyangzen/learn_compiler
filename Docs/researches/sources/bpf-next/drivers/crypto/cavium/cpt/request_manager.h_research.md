# Research: sources/bpf-next/drivers/crypto/cavium/cpt/request_manager.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/request_manager.h`
- Purpose: shared request-manager ABI for VF request/control words, SG component layout, completion tracking, and VQ command words.
- Important symbols/config: `union ctrl_info`, `union opcode_info`, `struct cpt_request_info`, `struct sglist_component`, `struct cpt_info_buffer`, `union vq_cmd_word{0,3}`, and `struct cpt_vq_command`.
- Integration/study notes: this is the software-side packet format consumed by `cptvf_reqmanager.c`. Constants like `MAX_SG_IN_CNT`, `MAX_SG_OUT_CNT`, and `PENDING_THOLD` explain later size checks and queue pressure behavior.
