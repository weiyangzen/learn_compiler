# Research: sources/bpf-next/drivers/watchdog/imgpdc_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/imgpdc_wdt.c`
- Purpose/integration: OF/platform watchdog for Imagination PDC hardware; exposes normal watchdog core operations plus restart, and derives bootstatus from hardware “tickle status”.
- Key symbols/dependencies: `PDC_WDT_CONFIG` encodes timeouts as powers of two clock cycles via `order_base_2()`, so `pdc_wdt_set_timeout()` rounds up; uses two enabled clocks (`sys`, `wdt`), memory-mapped registers, and `devm_watchdog_register_device()`.
- Risks/study notes: Requested timeout is not exact, only guaranteed to be at least the requested duration; max/min timeout depend on runtime clock rate validation; stop requires both clearing `ENABLE` and issuing a keepalive tickle, so hardware semantics matter for review.
