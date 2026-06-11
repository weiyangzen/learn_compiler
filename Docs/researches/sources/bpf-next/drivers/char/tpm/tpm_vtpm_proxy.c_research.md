# Research: sources/bpf-next/drivers/char/tpm/tpm_vtpm_proxy.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_vtpm_proxy.c`
Purpose: vTPM proxy infrastructure that creates `/dev/tpmX` devices backed by a userspace “server side” file descriptor from `/dev/vtpmx`. Important symbols: `struct proxy_dev`, server-side fops (`read/write/poll/release`), TPM-side ops (`vtpm_proxy_tpm_op_send/recv/status`), locality proxy command generation, async registration workqueue, and `VTPM_PROXY_IOC_NEW_DEV`. Dependencies/integration: bridges TPM core, anon inodes, miscdevice ioctl control plane, and userspace emulators; supports TPM2 via flags. Risks/study notes: state machine spans userspace and kernel threads (`STATE_*` bits); command/response buffering is single-slot; driver-specific locality commands are blocked from ordinary userspace traffic and synthesized internally.
