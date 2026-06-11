# Research: sources/bpf-next/drivers/clk/bcm/clk-kona.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-kona.c`
- Purpose: runtime implementation for Kona peripheral clocks and CCU policy/gate/divider/selector operations.
- Important symbols/configuration: low-level helpers `__ccu_read/__ccu_write`, write-access gating via `__ccu_write_enable()/disable()`, policy engine control, gate control (`__gate_commit`, `clk_gate()`), divider commit/rate math (`divider_read_scaled()`, `round_rate()`, `divider_write()`), selector commit (`selector_write()`), and `kona_peri_clk_ops`.
- Dependencies: `clk-kona.h` for the descriptor model and macros, Linux locking/MMIO/CCF utilities, `string_choices.h` for `str_enable_disable()`.
- Integration role: this is the execution engine for descriptors validated and registered by `clk-kona-setup.c`. It initializes hardware state in `kona_ccu_init()` and serves CCF callbacks afterward.
- Risks: many operations temporarily ungate clocks to push divider/selector changes; failures can leave hardware changed but software state rolled back best-effort only. Arithmetic relies on “scaled divisor” conventions and on `kona_dividers_valid()` preventing overflow. Protected-register writes must stay paired with the CCU lock.
- Study notes: the core abstraction is that dividers/selectors are cached in software (`scaled_div`, `clk_index`) and committed with gate+trigger choreography. The “policy engine” logic is a separate subsystem from normal rate changes.
