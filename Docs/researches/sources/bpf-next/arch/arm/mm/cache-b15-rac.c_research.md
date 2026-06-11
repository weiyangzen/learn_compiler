# Research: sources/bpf-next/arch/arm/mm/cache-b15-rac.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-b15-rac.c`
Driver for Broadcom Brahma-B15/B53 read-ahead cache (RAC), wrapping ARMv7 cache maintenance so whole-cache operations temporarily disable and flush RAC, then re-enable it. Important symbols are `BUILD_RAC_CACHE_OP`, `b15_rac_flags` (`RAC_ENABLED`, `RAC_SUSPENDED`), reboot/hotplug/syscore callbacks, and DT discovery via `"brcm,brcmstb-cpu-biu-ctrl"` plus CPU compatibles. It integrates with the generic v7 cache backend by exporting `b15_flush_kern_cache_all()` and by coordinating with suspend/resume and CPU hotplug states. Risks/study notes: concurrency is central here; correctness depends on the spinlock/flag protocol across reboot, kexec, hotplug, and suspend, and misdetecting CPU type changes the flush register offset.
