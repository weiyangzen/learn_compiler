# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.h`
- Purpose: declarations for the IPU6 ISYS CSI-2 subdevice and timing/error helpers.
- Important symbols: pad topology constants (`CSI2_PAD_SINK`, `NR_OF_CSI2_SRC_PADS`), timing coefficients for receiver setup, `struct ipu6_isys_csi2`, `struct ipu6_isys_csi2_timing`, and `struct ipu6_csi2_error`.
- Dependencies: ISYS subdev/video abstractions and forward declarations for stream/media descriptor types.
- Integration role: common type layer between CSI2 control code and other ISYS modules.
- Risks: `NR_OF_CSI2_VC` is 16 here, larger than standard 4-VC sensor assumptions, so route validation elsewhere matters; the struct carries mutable `receiver_errors` and `nlanes`.
- Study notes: small but useful for understanding the multi-source-pad CSI2 entity shape.
