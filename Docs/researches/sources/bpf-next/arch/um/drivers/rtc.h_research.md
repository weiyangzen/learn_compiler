# Research: sources/bpf-next/arch/um/drivers/rtc.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/rtc.h`
Purpose: public interface for UML RTC helper operations.

Important symbols/configuration: start/stop, enable/disable alarm, and time-travel alarm injection.

Dependencies/integration: implemented in `rtc_user.c`, consumed by `rtc_kern.c`.

Risks/study notes: interface explicitly carries a `timetravel` boolean, reflecting two distinct backend implementations.
