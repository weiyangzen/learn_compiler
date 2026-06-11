# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v5.c

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v5.c`
Version-5 hardware backend implementing memory sizing, register programming, command submission, and job scheduling for older MFC blocks. Important pieces are the bank-offset macros `OFFSETA/OFFSETB`, shared-memory helpers `s5p_mfc_write_info_v5()/read_info_v5()`, the codec-specific `s5p_mfc_set_enc_params_*()` writers, and `s5p_mfc_try_run_v5()`, which picks a runnable context, powers clocks, and dispatches open/init/frame/close commands based on `ctx->state`. Integration role is full execution backend for both encoder and decoder when `IS_MFCV6_PLUS(dev)` is false. Risks: heavy dependence on hard-coded buffer formulas and banked address translation, many direct register sequences are brittle to format/codec changes, and behavior is tightly coupled to state values and list ordering; study it with the v5 SHM offsets and command constants open because much configuration is split between registers and shared memory.
