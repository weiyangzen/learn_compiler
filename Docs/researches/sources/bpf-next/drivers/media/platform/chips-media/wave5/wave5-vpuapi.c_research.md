# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuapi.c

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuapi.c`
- Mid-layer firmware wrapper library: serializes hardware access with `hw_lock`, validates parameters, tracks stream/framebuffer state, and delegates actual register/command programming to backend routines in `wave5.h`.
- Key symbols: `wave5_vpu_init_with_bitcode()`, `wave5_vpu_flush_instance()`, decoder open/close/seq/frame APIs, encoder open/close/seq/frame APIs, `wave5_vpu_enc_give_command()`, `wave5_vpu_dec_give_command()`.
- Dependencies: runtime PM, delay/bug helpers, `wave5-vpuapi.h`, register defs, and backend functions such as `wave5_vpu_encode()`, `wave5_vpu_enc_get_result()`, `wave5_vpu_dec_get_result()`.
- Integration role: normalizes instance lifecycle for front-end files; stores open params and output metadata in `codec_info`, manages `pts_map`, stream pointers, auxiliary buffer freeing, and queue status reporting.
- Visible risks: `wave5_vpu_enc_close()` has apparent PM reference leaks on several error paths because it calls `pm_runtime_resume_and_get()` where a `put` would be expected; encoder `pts_map` is indexed by `src_idx` with fixed size 32, so correctness depends on queue index bounds matching hardware assumptions.
- Study notes: this file is where front-end state becomes firmware state; for encoder, the important sequence is `enc_open -> issue_seq_init -> complete_seq_init -> register_frame_buffer -> start_one_frame -> get_output_info -> enc_close`.
