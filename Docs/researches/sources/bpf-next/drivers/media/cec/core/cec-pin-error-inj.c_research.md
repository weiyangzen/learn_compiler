# Research: sources/bpf-next/drivers/media/cec/core/cec-pin-error-inj.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-pin-error-inj.c`
- Purpose: parses and reports debugfs-configurable fault injection for the software CEC pin engine.
- Important symbols: `struct cec_error_inj_cmd`, command table `cec_error_inj_cmds`, selectors `cec_pin_rx_error_inj`/`cec_pin_tx_error_inj`, parser `cec_pin_error_inj_parse_line`, and status dumper `cec_pin_error_inj_show`.
- Dependencies/integration: operates on `struct cec_pin` fields declared in `cec-pin-priv.h`; wired into debugfs via `cec-core.c` and `cec-pin.c` when `CONFIG_CEC_PIN_ERROR_INJ` is enabled.
- Risks: parser correctness matters because mode bits and argument positions are packed into shared arrays; a visible bug is that `tx-custom-high-usecs` stores into `tx_glitch_high_usecs`, which looks suspicious from the prompt alone.
- Study notes: commands distinguish per-opcode and wildcard injection, once/always/toggle modes, and bit-position arguments for timing/protocol corruption.
