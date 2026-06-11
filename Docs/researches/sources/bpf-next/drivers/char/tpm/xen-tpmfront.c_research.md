# Research: sources/bpf-next/drivers/char/tpm/xen-tpmfront.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/tpm/xen-tpmfront.c`
- Purpose: Xen frontend TPM driver that exposes a Xen vTPM backend as a Linux `tpm_chip`; transport is a Xen shared page plus event channel, not a generic TPM bus.
- Important symbols/config: `struct tpm_private` holds Xen/TMP state; `tpm_vtpm` wires `vtpm_status/send/recv/cancel` into TPM core; `setup_ring()` publishes `ring-ref`, `event-channel`, and requires backend `feature-protocol-v2`.
- Dependencies/integration: depends on Xenbus, grant table/ring helpers, event channels, and TPM core timeouts/duration calculation. `probe/remove/resume` are Xenbus lifecycle hooks; `backend_changed()` drives Xenbus state transitions.
- Risks/study notes: payload is limited to one page after `shr_data_offset()`, with explicit bounds checks; correctness depends on `barrier()/wmb()` around shared-state transitions; timeout/cancel paths collapse multiple failure modes to `-ETIME`, so debugging backend stalls may be coarse.
