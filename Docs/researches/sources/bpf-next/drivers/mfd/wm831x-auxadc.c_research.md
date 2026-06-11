# Research: sources/bpf-next/drivers/mfd/wm831x-auxadc.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm831x-auxadc.c`
- Purpose: AUXADC service layer for WM831x PMICs, with both interrupt-driven and polled conversion paths behind a common `wm831x->auxadc_read` callback.
- Important symbols/config: `struct wm831x_auxadc_req` queues pending IRQ-backed reads; `wm831x_auxadc_read_irq()` enables the converter, marks the source active, waits up to 500 ms, and returns `req->val`; `wm831x_auxadc_read_polled()` does a single-source conversion with `msleep(20)` and interrupt-status polling; `wm831x_auxadc_read_uv()` converts raw counts by multiplying by `1465`.
- Dependencies/integration: uses `wm831x_set_bits()`, `wm831x_reg_read()/write()`, `wm831x_irq()`, the PMIC IRQ/mask macros, a request list protected by `wm831x->auxadc_lock`, and installs its handler from `wm831x_auxadc_init()`.
- Risks: IRQ mode queues the request before all hardware enable steps succeed, so cleanup correctness depends on the shared `out` path; multiple waiters on the same input all complete with the same sample; the polled path hardcodes timing and only checks one status bit; several hardware disable/ack writes ignore return codes.
- Study notes: input decoding special-cases source `14` to `WM831X_AUX_CAL`; the IRQ path keeps conversions multiplexed via `auxadc_active`, while the polled path assumes exclusive single-source use.
