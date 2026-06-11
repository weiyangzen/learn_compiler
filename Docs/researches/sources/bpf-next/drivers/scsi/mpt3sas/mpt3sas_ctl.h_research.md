# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_ctl.h

Source group: `group-003244-90103b9f3f4c`
Grouped report: `Docs/researches/groups/group-003244-90103b9f3f4c_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_ctl.h`
- Purpose: ioctl/management ABI header defining misc-device names/minors, ioctl numbers, userspace-visible request/response structs, diag buffer control structures, and the exported in-kernel MCTP passthrough interface.
- Important symbols/configuration: `MPT2SAS_DEV_NAME`/`MPT3SAS_DEV_NAME`, minors `MPT2SAS_MINOR`/`MPT3SAS_MINOR`, magic `'L'`, and `MPT3_IOCTL_DEFAULT_TIMEOUT`; ioctl opcodes `MPT3IOCINFO`, `MPT3COMMAND`, event/diag/reset/mapping commands; capability bit `MPT3_IOCTL_IOCINFO_DRIVER_CAP_MCTP_PASSTHRU`; trace-buffer default UIDs `MPT2DIAGBUFFUNIQUEID` and `MPT3DIAGBUFFUNIQUEID`.
- ABI structs: `mpt3_ioctl_header` prefixes nearly all ioctls; `mpt3_ioctl_command` is the variable-length firmware passthrough container with userspace pointers and embedded message frame; `mpt3_ioctl_command32` preserves compat layout; event reporting uses fixed-size `MPT3_IOCTL_EVENTS`; diag register/query/release/read structures encode ownership, flags, product-specific dwords, offsets, and readback buffers.
- Dependencies: includes `mpt3sas_base.h` for MPI types and `htb_rel_query`; kernel-only `miscdevice.h` is conditionally included; bitfield PCI info layout is explicitly encoded in `mpt3_ioctl_pci_info`.
- Integration role: this file is the stable boundary shared by driver code and management tooling. `mpt3sas_ctl.c` implements the semantics; external kernel callers use `struct mpt3_passthru_command` plus `mpt3sas_get_device_count()` / `mpt3sas_send_mctp_passthru_req()`.
- Risks: many structs embed native pointers, so ABI correctness depends on architecture and compat handling; several fields are variable-length “header + payload” patterns (`mf[1]`, `event_data[1]`, `diagnostic_data[1]`), which require careful caller-side sizing; `event_types[4]` in `mpt3_ioctl_eventenable` is narrower than the query struct’s symbolic word count, so code relies on current firmware mask width.
- Study notes: read this header alongside `_ctl_ioctl_main()` and `_ctl_do_mpt_command()` to map each ioctl number to its concrete validation and copy semantics; the header documents intended ownership/state transitions for diag buffers more clearly than the implementation comments alone.
