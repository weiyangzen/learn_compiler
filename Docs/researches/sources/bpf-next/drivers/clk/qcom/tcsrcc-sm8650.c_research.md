# Research: sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8650.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8650.c`
Purpose: TCSR reference-clock controller for SM8650 and “milos” variants.

Important symbols/configuration: Exposes six branch gates for PCIe0/1, UFS, UFS pad, USB2, and USB3. Probe contains a compatibility-specific fixup for `qcom,milos-tcsr`: it rewrites the `tcsr_ufs_clkref_en` register offset to `0x31118` and nulls the USB2/USB3 clock entries.

Dependencies/integration: Standard QCOM CC platform registration with runtime mutation driven by `of_device_is_compatible()`.

Risks: Probe mutates global static clock descriptors and the global `tcsr_cc_sm8650_clocks[]` array in place. That is simple for a single-instance SoC driver but is not reentrant and would behave poorly if multiple compatible devices were ever instantiated or reprobed differently. The “milos” fixup also repurposes a UFS clock register onto what was originally the USB2 address, so cross-checking DT expectations is important.

Study notes: This is a concrete example of a Qualcomm driver carrying small SKU-specific variations by patching shared static data at probe time rather than duplicating whole tables.
