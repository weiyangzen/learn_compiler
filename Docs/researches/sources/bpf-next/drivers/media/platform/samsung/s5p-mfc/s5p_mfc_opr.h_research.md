# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr.h`
Core hardware ABI header. `struct s5p_mfc_regs` names a very large register map spanning common, decoder, and encoder registers across multiple hardware generations; `struct s5p_mfc_hw_ops` is the versioned vtable used everywhere through `s5p_mfc_hw_call(...)`. Integration role is central: this header defines the contract that `s5p_mfc_opr_v5.c` and `s5p_mfc_opr_v6.c` must satisfy. Study note: understanding this file is the fastest way to see which operations are abstracted versus hard-coded in the generic encoder/decoder paths.
