# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.h

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.h`
Purpose: SMU8 backend definitions for TOC/scratch-buffer based firmware management.

Important symbols/configuration: `enum smu8_scratch_entry` names both firmware blobs and scratch data blocks. `struct smu8_buffer_entry` adds a `firmware_ID` tag over BO metadata. `struct smu8_ih_meta_data` and `smu8_register_index_data_pair` describe IH restore metadata. `struct smu8_smumgr` tracks TOC indices, used-byte accounting, and multiple buffer arrays.

Dependencies: constants such as `MAX_NUM_FIRMWARE`, `MAX_NUM_SCRATCH`, and special scratch sizes shape BO sizing in the `.c` file.

Integration role: this is the in-memory bookkeeping for SMU8’s job/TOC loader model.

Risks: several arrays are fixed-size and populated procedurally. Adding firmware types or scratch consumers requires auditing capacity constants and the TOC builder together.

Study notes: the enum order matters because code often searches buffers by `firmware_ID` rather than by separate maps.
