# Research: sources/bpf-next/sound/soc/sof/intel/shim.h

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/shim.h`
- Purpose: central Intel SHIM/register/bitfield header plus the key hardware descriptor struct `sof_intel_dsp_desc`.
- Important symbols: `enum sof_intel_hw_ip_version`, many BYT/BDW-era SHIM register offsets and bit definitions, PCI power-control register macros, `SOF_INTEL_PROCEN_FMT_QUIRK`, `struct sof_intel_dsp_desc`, `get_chip_info()`, and extern declarations for Tangier ops/chip info.
- Dependencies: consumers include platform files across Intel SOF; function pointers in `sof_intel_dsp_desc` reference many platform-specific helpers.
- Integration role: this is the main ABI/config structure passed through `sof_dev_desc->chip_info`; platform files populate it, and generic/probe code reads it to decide IPC registers, power sequencing, SoundWire handling, and core topology.
- Risks: this header mixes multiple hardware generations. Register names are reused across families but comments note behavior can differ, so direct macro reuse must be validated per IP version.
- Study notes: treat `sof_intel_dsp_desc` as the cross-file contract. Most Intel platform C files are just different initializers for this struct plus ops setup.
