# Research: sources/bpf-next/drivers/peci/controller/peci-aspeed.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/peci/controller/peci-aspeed.c`
ASPEED PECI controller driver implementing the hardware transport for AST2400/2500/2600. Key symbols are the large register/bitfield block, `struct aspeed_peci`, controller enable/init/idle-reset helpers, `aspeed_peci_xfer`, IRQ completion handling, the custom divider clock (`clk_aspeed_peci_*`), DT property sanitization for `clock-frequency` and `cmd-timeout-ms`, and probe registration via `devm_peci_controller_add()`. It depends on the PECI core API, reset/clock frameworks, OF matching, and a 32-byte HW Tx/Rx buffer model. Risks/study notes: transfers hard-fail above 32 bytes, any non-`CMD_DONE` completion is collapsed to `-EIO`, non-idle detection triggers controller reset/reinit, and rate selection is approximate via divider search rather than exact table-based hardware profiles.
