# Research: sources/bpf-next/drivers/accel/habanalabs/goya/goya_coresight.c

Source group: `group-000986-5cab67f7ee9a`
Grouped report: `Docs/researches/groups/group-000986-5cab67f7ee9a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/goya/goya_coresight.c`
- Purpose: Goya-specific coresight/debug implementation for tracing and performance monitoring blocks, including STM, ETF, ETR, funnel, BMON, and SPMU configuration.
- Important symbols/configuration: the `debug_*_regs[]` tables map logical debug enum indices to register base addresses. `goya_config_stm()`, `goya_config_etf()`, `goya_config_etr()`, `goya_config_funnel()`, `goya_config_bmon()`, and `goya_config_spmu()` each program one block type. `goya_coresight_timeout()` is the common poll helper with longer PLDM timeouts.
- Dependencies: uses register maps/masks from Goya coresight/register headers, generic debug parameter structs from the habanalabs UAPI/common layer, and the shared polling/register access helpers from the main driver.
- Integration role: exposed through `goya_debug_coresight()` and `goya_halt_coresight()`, which are hooked into the ASIC ops table so user/debug tooling can configure trace sinks or collect monitor data through generic ioctl/debugfs flows.
- Risks: programming is almost entirely raw register-offset scripting with little abstraction, so mistakes are easy and review is hard. Validation is selective: some paths check buffer sizes and index bounds, but many register-level semantic constraints are implicit. Disable paths for ETR/SPMU reuse caller-provided output buffers and sizes, so misuse by upper layers can silently drop data.
- Study notes: ETR is the most security-sensitive path here because it writes trace data into a device-visible buffer and explicitly alters AXI privilege/security bits when firmware security is off. SPMU disable is also notable because it doubles as the readout path, returning counter values, overflow status, and cycle count.
