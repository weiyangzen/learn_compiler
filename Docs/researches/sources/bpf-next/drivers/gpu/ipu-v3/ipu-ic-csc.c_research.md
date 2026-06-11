# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-ic-csc.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-ic-csc.c`
- Pure coefficient-selection logic for Image Converter CSC: RGB<->RGB, YUV<->YUV, and RGB<->YUV conversions across BT.601/BT.709 and full/limited quantization.
- Important symbols are the `ipu_ic_csc_params` tables, `calc_csc_coeffs()`, `__ipu_ic_calc_csc()`, and `ipu_ic_calc_csc()`. `QUANT_MAP()` reduces quantization handling to a full-vs-limited choice.
- Integration role is to provide CSC parameter blocks consumed by `ipu-ic.c`. Risks/study notes: only BT.601 and BT.709 are handled here; unsupported encodings return `-ENOTSUPP`; the logic is table-driven and easy to audit but not extensible without adding new tables.
