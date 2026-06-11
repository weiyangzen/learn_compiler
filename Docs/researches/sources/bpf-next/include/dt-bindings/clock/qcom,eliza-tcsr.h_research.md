# Research: sources/bpf-next/include/dt-bindings/clock/qcom,eliza-tcsr.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,eliza-tcsr.h`
Purpose: TCSR clock-reference enable binding for Eliza. It exports only six enable-style IDs for HDMI, two PCIe refs, UFS, USB2, and USB3. Integration: unlike GCC/DISP_CC, this likely controls reference-clock gating bits in the TCSR block rather than a full programmable clock tree. Risk/study note: these are effectively boolean refclock controls but still carried through the generic clock binding ABI.
