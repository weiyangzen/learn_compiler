# Research: sources/bpf-next/drivers/clk/hisilicon/Kconfig

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/Kconfig`
Purpose: Kconfig menu for multiple HiSilicon clock and reset drivers.

Important symbols/configuration: per-SoC clock symbols (`COMMON_CLK_HI3516CV300`, `COMMON_CLK_HI3519`, `COMMON_CLK_HI3559A`, `COMMON_CLK_HI3660`, `COMMON_CLK_HI3670`, `COMMON_CLK_HI3798CV200`, `COMMON_CLK_HI6220`), shared `RESET_HISI`, and optional stub clock drivers for Hi6220/Hi3660 when `MAILBOX` is available.

Dependencies: `ARCH_HISI`, `COMPILE_TEST`, `MAILBOX`, `RESET_CONTROLLER`.

Integration role: controls which source files in `drivers/clk/hisilicon/` and reset support are compiled, with some defaults tied to matching architectures.

Risks: mixed `bool` and `tristate` usage across SoCs means build/link behavior differs between drivers; stub drivers depend on mailbox and are expert-gated.

Study notes: `RESET_HISI` is separated so clock drivers can `select` it where needed.
