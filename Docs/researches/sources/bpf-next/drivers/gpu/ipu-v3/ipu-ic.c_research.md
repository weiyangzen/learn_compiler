# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-ic.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-ic.c`
- Manages Image Converter tasks (encoder, viewfinder, post-processor): resize coefficient generation, CSC TPMEM programming, task enable/disable, rotator usage tracking, and IDMAC-facing per-channel setup.
- Key symbols are `ipu_ic_task_init_rsc()`, `ipu_ic_task_idma_init()`, `ipu_ic_task_enable()/disable()`, `calc_resize_coeffs()`, and `init_csc()`. `ic_task_reg[]` and `ic_task_bit[]` define task-specific register layouts and control bits.
- It is the main compute block underneath `ipu-image-convert.c`. Risks/study notes: resize rejects >4096 input, >1024 output, or >4:1 downsize; channel semantics are hard-coded in a large switch on channel number; rotation/graphics flags are stateful and only cleared on disable.
