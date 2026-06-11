# Research: sources/bpf-next/drivers/clk/qcom/tcsrcc-kaanapali.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-kaanapali.c`
Purpose: TCSR reference-clock enable controller for Kaanapali/SM8750-family hardware.

Important symbols/configuration: Four branches gate PCIe0, UFS, USB2, and USB3 reference clocks. The register block is sparse relative to active offsets (`0x15044` etc.), so `max_register` is set much higher (`0x3d000`) than the active range.

Dependencies/integration: Standard QCOM CC platform probe with DT bindings from `qcom,sm8750-tcsr.h`.

Risks: `tcsr_pcie_0_clkref_en` has no explicit parent while the others reference `DT_BI_TCXO_PAD`; that may be intentional because the bit acts as a pure gate, but it is an asymmetry worth checking when comparing with sibling drivers. Unused mux/divider includes indicate template reuse.

Study notes: This file shows that TCSR clock-ref drivers sometimes model only the gate and not the parent relationship, depending on how the binding is expected to be consumed.
