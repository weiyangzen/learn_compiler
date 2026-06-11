# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-cpd.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-cpd.h`
- Purpose: defines the CPD on-disk/on-memory structures, image-type constants, and package-directory-related limits.
- Important symbols: `struct ipu6_cpd_hdr`, `struct ipu6_cpd_ent`, `struct ipu6_cpd_module_data_hdr`, metadata component variants for IPU6 vs IPU6SE, and `struct ipu6_cpd_client_pkg_hdr`.
- Dependencies: used by CPD parsing/validation and implicitly by firmware/authentication code.
- Integration role: ABI contract for firmware container parsing; `isp->cpd_metadata_cmpnt_size` selects between metadata variants at runtime.
- Risks: all structures are `__packed`; header-length differences between IPU6 and IPU6SE are documented but not abstracted here.
- Study notes: this file is mostly firmware ABI, not driver policy; constants like `IPU6_CPD_METADATA_IMAGE_TYPE_MAIN_FIRMWARE` explain validation checks in `ipu6-cpd.c`.
