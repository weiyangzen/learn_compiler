# Research: sources/bpf-next/mm/page_reporting.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_reporting.c`
- **Purpose:** Implements free-page reporting, where free pages are isolated, handed to a registered device/driver for reporting, then returned to the buddy lists as reported pages.
- **Important symbols/config:** Global/module parameter `page_reporting_order` selects the minimum free-order threshold; `page_reporting_register()` and `page_reporting_unregister()` manage a single active `page_reporting_dev_info`; workqueue state machine uses `PAGE_REPORTING_IDLE/REQUESTED/ACTIVE`; `page_reporting_cycle()` isolates unreported free pages into a scatterlist and calls `prdev->report()`.
- **Dependencies:** Uses zones/free areas, page isolation helpers, scatterlists, delayed work, static keys, RCU for `pr_dev_info`, and buddy `PageReported` state.
- **Integration role:** Provides the engine behind free-page reporting used by hypervisors or devices that want to learn about newly freed pages without intercepting every free synchronously.
- **Risks:** Only one reporting device can register; the code drops `zone->lock` around `report()` and then restarts list traversal, so ordering is opportunistic; progress is gated by watermarks and a per-list budget, meaning reporting is deliberately incremental rather than exhaustive in one pass.
- **Study notes:** The fast path is notification-only; actual work is deferred and batched. Reported pages are only marked `PageReported` if the buddy structure still matches the isolated order after reinsertion.
