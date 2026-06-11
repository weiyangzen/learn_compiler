# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gsp.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gsp.c`
- Purpose: main r535 GSP-RM integration layer for Nouveau. It boots firmware, builds shared queues/args, registers RPC/event handlers, translates RM metadata into nvkm state, and handles suspend/resume plus teardown.
- Important symbols: `r535_gsp_intr`, `r535_gsp_msgq_work`, `r535_gsp_get_static_info`, `r535_gsp_rpc_set_registry`, `r535_gsp_set_system_info`, `r535_gsp_msg_run_cpu_sequencer`, `r535_gsp_libos_init`, `nvkm_gsp_radix3_sg`, `r535_gsp_oneinit`, `r535_gsp_init`, `r535_gsp_fini`, exported API table `r535_gsp`.
- Dependencies: heavy coupling to `nvkm_gsp` core helpers, Falcon/MMIO ops, ACPI, DMA/SG APIs, debugfs, RM ABI structs from `nvrm/*.h`, and RPC/event numbers from `rpcfn.h`/`msgfn.h`.
- Integration role: this is the per-generation policy layer behind `rm->api->gsp`; other r535 modules plug into the hooks it installs here. It also seeds internal RM handles (`hInternalClient/Device/Subdevice`) used by later display/FIFO/GR controls.
- Risks: many hard-coded buffer sizes, register offsets, opcodes, and RM assumptions; queue/ring handling and continuation RPCs are easy ABI break points; registry parsing accepts mixed numeric/string values from a module param; debugfs retention path has significant lifetime complexity.
- Study notes: follow the init path in order `oneinit -> libos/rmargs/system_info/registry -> init -> postinit`; suspend path combines FBSR metadata, radix3 construction, RM unload RPC, and delayed resume cleanup; engine index translation here is the bridge from RM interrupt tables to nvkm subdev routing.
