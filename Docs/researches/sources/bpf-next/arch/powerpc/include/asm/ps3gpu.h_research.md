# Research: sources/bpf-next/arch/powerpc/include/asm/ps3gpu.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ps3gpu.h`
Purpose: small PS3 GPU LV1 helper layer for display sync/flip and framebuffer blit/setup operations.

Important symbols/configuration: LV1 GPU context attribute IDs (`L1GPU_CONTEXT_ATTRIBUTE_*`), sync constants, global `ps3_gpu_mutex`, and inline wrappers `lv1_gpu_display_sync()`, `lv1_gpu_display_flip()`, `lv1_gpu_fb_setup()`, `lv1_gpu_fb_blit()`, `lv1_gpu_fb_close()`.

Dependencies: mutex API and `lv1_gpu_context_attribute()` from `lv1call.h`.

Integration role: wraps repetitive LV1 context-attribute calls in typed helpers used by PS3 display/framebuffer code.

Risks: wrappers are thin and perform no validation; correctness depends entirely on passed context handle, offsets, and sizes.

Study notes: `L1GPU_FB_BLIT_WAIT_FOR_COMPLETION` is a high-bit flag on blit arguments, implying some callers can request synchronous completion behavior.
