# Research: sources/bpf-next/drivers/clk/clk-versaclock7.c

Source group: `group-001099-c1c0a7c5f8c3`
Grouped report: `Docs/researches/groups/group-001099-c1c0a7c5f8c3_research.md`

## `sources/bpf-next/drivers/clk/clk-versaclock7.c`
- Purpose: paged-regmap common-clock driver for VersaClock 7 family devices, currently only `renesas,rc21008a`, exposing an existing hardware configuration as one fixed-rate APLL feeding configurable FODs/IODs and then output enable clocks.
- Important symbols/configuration: 16-bit paged addressing via `VC7_PAGE_ADDR` and `vc7_range_cfg`; `vc7_apll_data` caches XO/APLL divider state but does not support reprogramming; FOD/IOD register packing is defined by `VC7_REG_FOD_*` and `VC7_REG_IOD_*`; output-to-bank mapping is hard-coded through `RC21008A_index_to_output_mapping` and `output_bank_mapping`.
- Dependencies/integration: uses `regmap` with little-endian multi-byte bulk I/O, `clk-provider`, `i2c`, and DT parent `"xin"`; output parents are inferred from live bank-source registers, and unsupported direct-input bank sources are rejected by `vc7_get_bank_clk()`.
- Risks: `vc7_get_apll_rate()` returns an `unsigned long` but propagates negative read errors as that type, and `vc7_probe()` does not validate the result before registering the fixed-rate APLL; `vc7_fod_set_rate()` and `vc7_iod_set_rate()` ignore the return value from `vc7_write_fod()`/`vc7_write_iod()` and always report success; the driver explicitly does not support remapping banks, direct CLKIN sources, or changing the APLL.
- Study notes: FOD math is the most complex part: first stage is fractional with a fixed `2^34` denominator, second stage is optional integer with an implicit extra divide-by-2; helper routines `vc7_64_mul_64_to_128()` and `vc7_128_div_64_to_64()` exist only to keep those rate calculations precise without native 128-bit arithmetic.
