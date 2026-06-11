# Research: sources/bpf-next/drivers/scsi/scsi_common.c

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/scsi_common.c`
Purpose: common initiator/target helpers for SCSI command sizes, device-type strings, persistent reservation type mapping, LUN packing/unpacking, and sense-buffer normalization/building/editing.

Important symbols/configuration: `scsi_command_size_tbl` is exported and ABI-relevant; `scsi_device_type()` exposes fixed-width strings also noted as `/proc/scsi/scsi` ABI; PR mapping helpers translate between SCSI and block enums; `scsilun_to_int()` and `int_to_scsilun()` encode/decode 8-byte LUNs; sense helpers include `scsi_normalize_sense()`, `scsi_sense_desc_find()`, `scsi_build_sense_buffer()`, `scsi_set_sense_information()`, and `scsi_set_sense_field_pointer()`.

Dependencies: uses only generic kernel helpers plus `scsi/scsi_common.h` and `uapi/linux/pr.h`; widely reusable by both core and drivers.

Integration role: low-level utility layer beneath the midlayer and target code. Several functions are exported GPL or non-GPL for broad kernel reuse.

Risks: device-type strings are part of userspace ABI and must remain stable; sense-buffer mutators must respect descriptor vs fixed format length rules, and buffer-size checks are the main safety mechanism.

Study notes: this file is mostly pure transformations. The most operationally important pieces are the sense helpers because many higher layers rely on normalized sense parsing.
