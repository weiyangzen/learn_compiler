# Research: sources/bpf-next/drivers/hv/mshv_vtl.h

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_vtl.h`
Purpose: userspace-facing run-structure definition for VTL-related execution context exchange.

Important symbols/configuration: `struct mshv_vtl_run` contains a cancel field, return-action size, fixed-size exit message buffer, a union holding either `struct mshv_vtl_cpu_context` or 1024 bytes of reserved growth space, and a fixed-size return-actions buffer. Header uses `GPL-2.0 WITH Linux-syscall-note`, signaling UAPI intent.

Dependencies/integration: depends on `linux/mshv.h` for `MSHV_MAX_RUN_MSG_SIZE` and `struct mshv_vtl_cpu_context`, and on fixed-width Linux types.

Risks: this is ABI surface. Buffer sizes and reserved area are compatibility-critical, and any layout change would affect userspace. The reserved union suggests planned extensibility but also means consumers must honor `vtl_ret_action_size` rather than assuming full-buffer validity.

Study notes: no implementation is shown here, so only the data contract is visible.
