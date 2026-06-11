# Research: sources/bpf-next/include/linux/mailbox/exynos-message.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/mailbox/exynos-message.h`
- Purpose: minimal Exynos mailbox message descriptor.
- Important symbols: channel-type constants `EXYNOS_MBOX_CHAN_TYPE_DOORBELL` / `_DATA` and `struct exynos_mbox_msg { chan_id, chan_type; }`.
- Dependencies/integration: lets mailbox clients identify a channel and whether it is doorbell- or data-style.
- Risks/study notes: there is no payload here; actual data exchange must be handled out-of-band or by controller-specific conventions.
