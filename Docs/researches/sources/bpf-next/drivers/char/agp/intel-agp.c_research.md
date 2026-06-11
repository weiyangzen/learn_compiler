# Research: sources/bpf-next/drivers/char/agp/intel-agp.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/intel-agp.c`
- Purpose: Intel host-bridge AGPGART driver for older discrete/host AGP chipsets; programs chipset registers and wires Intel-specific bridge descriptions into the generic AGP core.
- Important symbols: per-chip `*_configure()`, `*_cleanup()`, `*_fetch_size()`, `*_tlbflush()` helpers; `intel_generic_driver` and variant driver tables; chipset lookup table `intel_agp_chipsets[]`; PCI entrypoints `agp_intel_probe()` / `agp_intel_remove()`.
- Dependencies: uses `intel-agp.h` register definitions, generic AGP helpers from `generic.c`, and `intel_gmch_probe()` from `intel-gtt.c` to divert GMCH/integrated-graphics cases away from classic AGP.
- Integration role: for classic Intel AGP bridges it selects a bridge driver by PCI ID and registers it with AGP core; for GMCH-backed devices it defers to the fake-AGP/GTT path.
- Risks: heavy duplication across `*_configure()` functions makes register differences easy to regress; `agp_intel_resume()` blindly calls `bridge->driver->configure()` with no bridge re-discovery; several flows depend on BIOS/resource quirks and PCI BAR repair.
- Study notes: distinguish classic AGP bridge handling here from GMCH/GTT handling in `intel-gtt.c`; the driver tables show exactly which operations are Intel-specific vs generic.
