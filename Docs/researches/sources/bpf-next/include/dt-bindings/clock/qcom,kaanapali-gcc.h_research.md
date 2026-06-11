# Research: sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gcc.h`
- Kaanapali GCC binding covering PCIe0, UFS PHY, USB3 primary, SDCC2/4, EVA/video, camera/display/GPU fabrics, PDM, and several QUPV3 wrappers including I2C-core and IBI-control resources, plus resets/GDSCs.
- This is a modern mixed-use GCC file with both common infrastructure and specialized serial-wrapper clocks. Risks come from inconsistent wrapper numbering and the coexistence of generic QUPV3 clocks with dedicated I2C-core symbols.
