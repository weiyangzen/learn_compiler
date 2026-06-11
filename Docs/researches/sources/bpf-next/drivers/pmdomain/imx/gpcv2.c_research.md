# Research: sources/bpf-next/drivers/pmdomain/imx/gpcv2.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/gpcv2.c`
- **Purpose:** i.MX7/i.MX8M-family GPCv2 provider. It defines many SoC-specific PM domains and implements power-up/down sequences with optional regulator, reset, clock, and handshake handling.
- **Important symbols/configuration:** `struct imx_pgc_domain` carries genpd plus register layout, bit encodings, optional regulator/reset/clocks, PGC bitmap, keep-clocks flag, and backing device. `imx_pgc_power_up()` / `imx_pgc_power_down()` execute the generic sequence. Large static tables (`imx7_pgc_domains`, `imx8m*_pgc_domains`) encode names, request bits, handshake bits, and PGC indices. `imx_pgc_domain_probe()` registers each per-domain provider; `imx_gpcv2_probe()` builds those child devices from DT.
- **Dependencies:** Regmap MMIO, runtime PM, regulators, resets, bulk clocks, OF child nodes, and genpd OF helpers. Sleep handling uses system PM ops to keep runtime PM reference counts consistent with genpd sleep paths.
- **Integration role:** This is the upstream provider layer for many later block-controller drivers. Each child node becomes its own genpd provider, which consumers and blk-ctrl drivers attach to by name.
- **Risks:** Static per-SoC domain descriptors are copied into child-device platform data and then mutated. Some domains intentionally skip PGC sequencing (`bits.pxx == 0`) and rely only on ADB handshakes. `keep_clocks` changes cleanup behavior and is critical for domains with fragile handshakes. Lockdep subclass adjustment indicates real nested-locking complexity when domains themselves have `power-domains` parents.
- **Study notes:** The file is table-driven: first understand `imx_pgc_power_up/down()`, then read one SoC table, then the shared probe path. The `bits` fields are the hardware contract.
