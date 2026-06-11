# Research: sources/bpf-next/drivers/soc/sophgo/Kconfig

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/sophgo/Kconfig`
- Purpose/integration: Declares Sophgo SoC driver build options; `SOPHGO_CV1800_RTCSYS` and `SOPHGO_SG2044_TOPSYS` are tristates under `ARCH_SOPHGO || COMPILE_TEST`.
- Key details/risks: Both select `MFD_CORE`, showing these are parent MFD/syscon-style drivers rather than end-function drivers. Study note: help text indicates subdevice expectations (`cv1800-rtcsys`, `sg2044-topsys`) and the Makefile maps these symbols directly to object files.
