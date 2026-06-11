# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi6220-stub.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi6220-stub.c`
Purpose: stub clock driver exposing a single rate-changeable ACPU clock via mailbox/SRAM protocol rather than direct CCM programming. Key pieces are `struct hi6220_stub_clk`, the DFS SRAM offsets (`ACPU_DFS_*`), mailbox message layout, and `hi6220_stub_clk_ops`.
Dependencies/integration: uses `syscon_regmap_lookup_by_phandle()` for SRAM-backed DFS state, mailbox framework for firmware communication, and registers one OF clock provider named `"acpu0"`. Only `HI6220_STUB_ACPU0` is actually implemented even though more stub IDs are defined.
Risks/study notes: error handling is shallow in rate paths; `regmap_read/write()` and `mbox_send_message()` results are ignored. `determine_rate` constrains by firmware-exposed max/lock registers, but `set_rate` does not revalidate; unsupported IDs only log errors, so extension work needs to wire real per-ID behavior rather than assume the enum is complete.
