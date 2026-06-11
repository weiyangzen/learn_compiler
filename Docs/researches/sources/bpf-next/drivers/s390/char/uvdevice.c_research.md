# Research: sources/bpf-next/drivers/s390/char/uvdevice.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/uvdevice.c`
- Purpose: misc-device ioctl gateway that forwards selected Ultravisor calls from userspace to UV with basic kernel-side validation and copy-in/copy-out.
- Important symbols/config: `ioctl_nr_to_uvc_bit[]` maps ioctl numbers to UV call bits; `uvio_copy_and_check_ioctl()` validates the outer control block; per-command handlers implement attestation, add/list/lock/retrieve secret flows and populate `uv_rc`/`uv_rrc`.
- Dependencies/integration/risks/study notes: depends on `asm/uvdevice.h`, `asm/uv.h`, CPU feature gating, and UV call helpers like `uv_call_sched()`/`uv_list_secrets()`; the driver deliberately does minimal semantic validation beyond buffer sizes and reserved fields. Main risks are user-buffer choreography and the fact that UV command failures are surfaced as UV return codes rather than Linux errors.
