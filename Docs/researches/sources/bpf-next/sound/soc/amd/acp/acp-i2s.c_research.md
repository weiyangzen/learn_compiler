# Research: sources/bpf-next/sound/soc/amd/acp/acp-i2s.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-i2s.c`
Purpose: generic ACP I2S/TDM DAI operations for the newer modular AMD ACP stack.

- Important symbols: clock-programming helper `acp_set_i2s_clk()`, DAI ops `acp_i2s_set_fmt`, `acp_i2s_set_tdm_slot`, `acp_i2s_hwparams`, `acp_i2s_prepare`, `acp_i2s_trigger`, `acp_i2s_startup`, and exported `asoc_acp_cpu_dai_ops`.
- Dependencies: `amd.h` types/macros, `struct acp_chip_info` and `struct acp_stream`, per-revision register layouts, and upstream component/CPU-DAI registration done elsewhere.
- Integration role: stores stream routing metadata in `struct acp_stream`, programs sample resolution/TDM format/clock divisors/FIFO windows, and enables threshold interrupts for SP/BT/HS I2S instances.
- Risks: behavior changes by ACP revision are spread across switch statements; TDM slot encoding differs between revisions; several calculations only support specific formats/channels; trigger assumes ring-buffer/fifo state already prepared by other ACP layers.
- Study notes: this file is best read alongside `acp-legacy-common.c`, which provides complementary restore/IRQ/common-hw logic for the same modular stack.
