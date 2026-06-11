# Research: sources/bpf-next/sound/soc/intel/catpt/loader.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/loader.c`
Firmware/resource loader and D3 context save/restore path: defines packed firmware headers, SRAM resource helpers, DMA-based dumping/restoration of stream/module/memdump state, base firmware loading, and first-boot postprocessing. It integrates with PM resume/suspend and module templates via `catpt_boot_firmware()`/`catpt_first_boot_firmware()`; study `catpt_load_block()`, `catpt_restore_basefw()`, and `catpt_arm_stream_templates()` usage, and note two visible risks: firmware parsing validates signatures/module IDs but not full file bounds, and `catpt_request_region()` assumes `root->child` exists before dereferencing.
