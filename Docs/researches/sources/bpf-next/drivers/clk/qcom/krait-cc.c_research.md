# Research: sources/bpf-next/drivers/clk/qcom/krait-cc.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/krait-cc.c`
- Purpose: builds the composite Krait CPU/L2 clock tree out of HFPLL dividers, secondary muxes, and primary muxes, then exposes per-CPU and L2 clocks to DT consumers.
- Important symbols: `krait_notifier_cb()` temporarily switches muxes to a safe parent during HFPLL rate changes; `krait_add_div()`, `krait_add_sec_mux()`, and `krait_add_pri_mux()` dynamically create the layered clock objects; `krait_add_clks()` assembles one chain per CPU or for L2.
- Dependencies: depends heavily on `clk-krait.h` custom clock ops/types, CPU topology macros (`for_each_possible_cpu`, `for_each_online_cpu`), and standard clk registration/notifier APIs.
- Integration role: probe creates a fixed-rate `qsb` safe source, optionally a shared `acpu_aux`, allocates up to four CPU clocks plus L2, enables them to pin refcounts, then deliberately toggles rates to force HFPLL/mux reinitialization and publish stable current rates before registering an OF provider.
- Risks: several helper functions use static parent-data arrays and then mutate their contents per instantiation; that pattern works only if registrations consume/copy the needed state as expected. Probe also forcefully sets rates to `aux_rate`, then `2`, then back, which is inherently hardware-specific and risky if clock ops change semantics.
- Study notes: this file is more procedural than descriptor-based QCOM CC drivers; the notifier-driven safe-parent switching is the key mechanism to understand before touching Krait rate change behavior.
