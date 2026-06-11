# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-hw.c

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-hw.c`
- Purpose: main Wave5 firmware/MMIO backend implementing VPU init/reset/sleep, command submission, query/result handling, decoder/encoder instance setup, framebuffer registration, and parameter validation.
- Important symbols: transport helpers `wave5_bit_issue_command`, `send_firmware_command`, `wave5_send_query`; lifecycle `wave5_vpu_init`, `wave5_vpu_re_init`, `wave5_vpu_sleep_wake`, `wave5_vpu_reset`; decode path `wave5_vpu_build_up_dec_param`, `wave5_vpu_dec_init_seq`, `wave5_vpu_decode`, `wave5_vpu_dec_get_result`; encode path `wave5_vpu_build_up_enc_param`, `wave5_vpu_enc_init_seq`, `wave5_vpu_encode`, `wave5_vpu_enc_get_result`; validation via `wave5_vpu_enc_check_open_param`.
- Dependencies: `wave5-vpu.h`, `wave5.h`, `wave5-regdefine.h`, `wave5-vdi` register/DMA helpers, Linux polling/bitfield APIs.
- Integration role: this is the real firmware ABI implementation beneath the V4L2 frontends; higher layers populate `vpu_instance`/open params and this file translates them into register writes and query parsing.
- Risks: behavior is heavily product-specific (`WAVE515` vs `WAVE521*`) and register programming is order-sensitive. Several TODOs leave secondary-AXI SRAM sizing unimplemented for some products, so advertised SRAM optimization is incomplete. Many functions have multi-step allocation/cleanup paths where partial failure must stay balanced.
- Study notes: follow the firmware protocol in order: init VPU, create instance, init seq, register framebuffers, pic run, query results, then destroy/flush. The queue-status fields are carried through many paths and are part of flow control, not just diagnostics.
