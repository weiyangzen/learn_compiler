# Research: sources/bpf-next/include/linux/qed/storage_common.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/qed/storage_common.h`
Large firmware ABI header for storage offload: SCSI/iSCSI/FCoE queue geometry, opcodes, descriptors, and init-ramrod payloads. Important pieces are BDQ IDs/counts, opaque unions, `scsi_bd`/`scsi_sge`/`scsi_init_func_*` layouts, and `q_validity` bit masks; integration role is driver<->FW shared memory/command formatting, and risks are exact layout/endianness, dependency on unseen `regpair` and queue-count macros, and manually maintained bitfield packing.
