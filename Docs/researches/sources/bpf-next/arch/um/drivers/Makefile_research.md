# Research: sources/bpf-next/arch/um/drivers/Makefile

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/Makefile`
Purpose: kbuild manifest for UML drivers and mixed kernel/user object aggregation.

Important symbols/configuration: composite objects like `vector-objs`, `mconsole-objs`, `ubd-objs`, `rtc-objs`, `vfio_uml-objs`; `obj-$(CONFIG_...)` conditionally includes devices; `USER_OBJS` marks host-side objects; `CFLAGS_null.o` injects `DEV_NULL`; `CFLAGS_xterm.o` bakes the configured emulator string.

Dependencies/integration: includes `arch/um/scripts/Makefile.rules`, which likely handles the mixed host/kernel build model. Channel, block, RTC, networking, and watchdog drivers are all registered here.

Risks/study notes: UML relies on split kernel/user objects for several devices, so wrong object grouping breaks runtime helper behavior. The comment about `pcap` shows a known kbuild limitation and hints at dead/disabled linkage paths.
