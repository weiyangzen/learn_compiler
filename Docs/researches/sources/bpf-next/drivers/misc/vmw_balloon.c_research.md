# Research: sources/bpf-next/drivers/misc/vmw_balloon.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/vmw_balloon.c`
- Purpose: VMware guest balloon driver that coordinates guest memory inflation/deflation with the hypervisor, including batching, 2MB-page support, VMCI doorbell wakeups, optional shrinker integration, and debugfs stats.
- Important symbols: global `struct vmballoon balloon`; hypervisor protocol enums/capabilities/commands; batch entry ABI `struct vmballoon_batch_entry`; work item `vmballoon_work`; inflation/deflation helpers; optional migration hook `vmballoon_migratepage()`.
- Core flow: late init verifies VMware hypervisor, initializes balloon state, shrinker, balloon migration hooks, and schedules periodic work. Work handles reset if needed, fetches hypervisor target size, then inflates or deflates toward target. Reset re-negotiates protocol capabilities, batching, VMCI doorbell, and guest ID.
- Dependencies: VMware backdoor port protocol (`inl` on `0x5670`), VMCI doorbells, generic balloon/page migration APIs, shrinker, debugfs, delayed work, x86 hypervisor detection.
- Integration role: mediates host memory reclamation while keeping Linux aware of ballooned pages, including special handling for 2MB pages that are kept on a private huge-page list rather than generic balloon migration lists.
- Risks: complex concurrency around `conf_sem`, `comm_lock`, workqueue, shrinker, and migration paths. Reset is intentionally racy and handled opportunistically. Hypervisor refusals are common-state, not fatal, so reasoning about size/accounting requires following the refused-page lists carefully.
- Study notes: break the file into subsystems: protocol/reset negotiation, page allocation/accounting, inflate/deflate loops, async triggers (timer/doorbell/shrinker), and observability (`debugfs`). The 2MB-page fallback path that splits refused huge pages into 4K pages is an important optimization detail.
