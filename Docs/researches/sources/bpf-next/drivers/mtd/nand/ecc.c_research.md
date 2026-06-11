# Research: sources/bpf-next/drivers/mtd/nand/ecc.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/ecc.c`
- Purpose: generic NAND ECC engine framework, default OOB layout helpers, device-tree ECC config parsing, request-bounce/tweaking, and on-host engine registry.
- Important symbols/config: the abstraction surface is `nand_ecc_init_ctx()`, `nand_ecc_prepare_io_req()`, `nand_ecc_finish_io_req()`, and cleanup. OOB layout helpers cover small-page, large-page, and legacy large-page Hamming layouts. DT parsing populates `nand->ecc.user_conf` from `nand-no-ecc-engine`, `nand-use-soft-ecc-engine`, `nand-ecc-engine`, `nand-ecc-placement`, `nand-ecc-algo`, `nand-ecc-step-size`, `nand-ecc-strength`, and `nand-ecc-maximize`. Engine discovery uses a global `on_host_hw_engines` list.
- Dependencies/integration: this is the hub tying together NAND controllers, software engines, and platform ECC drivers. Request-tweaking helpers ensure full-page/full-OOB coverage so ECC logic can safely run on partial user requests.
- Risks: `nand_ecc_tweak_req()` rewrites requests to use bounce buffers; every caller must later run `nand_ecc_restore_req()` or data/OOB results will not be copied back correctly. On-host engine matching is strict: DT phandle lookup must resolve to the exact registered engine device.
- Study notes: this file is mostly policy and plumbing rather than math. It is the right place to understand how engine type, placement, and algorithm selection flow from DT/user config into concrete engine objects.
