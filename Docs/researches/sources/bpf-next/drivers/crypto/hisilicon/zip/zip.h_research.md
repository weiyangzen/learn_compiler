# Research: sources/bpf-next/drivers/crypto/hisilicon/zip/zip.h

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/zip/zip.h`
Purpose: shared ZIP driver header defining SQE layout, device/DFX structs, capability enum values, and cross-file function prototypes.

Important symbols/configuration: `struct hisi_zip_sqe` is the compression/decompression descriptor ABI; `struct hisi_zip` embeds `struct hisi_qm`; `struct hisi_zip_dfx` defines per-device debug counters; `enum zip_cap_table_type` indexes capability tables consumed by `zip_main.c`.

Dependencies: list support and the generic HiSilicon QM header.

Integration role: `zip_crypto.c`, `zip_main.c`, and `dae_main.c` all depend on the SQE layout and shared device types declared here. It is the narrow ABI between control plane and request plane.

Risks: as with SEC descriptors, SQE field positions are hardware ABI. Many fields are unnamed `dwN` words, so correct interpretation depends entirely on macros in `zip_crypto.c`. Capability enum ordering must stay aligned with the capability tables in `zip_main.c`.

Study notes: pair this with the `HZIP_*` field masks in `zip_crypto.c`; the header alone gives layout, not semantics.
