# Research: sources/bpf-next/drivers/net/fjes/Makefile

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/Makefile`
- Purpose: Kbuild manifest for the FUJITSU Extended Socket driver.
- Important symbols/config: `obj-$(CONFIG_FUJITSU_ES) += fjes.o` and `fjes-objs := fjes_main.o fjes_hw.o fjes_ethtool.o fjes_trace.o fjes_debugfs.o`.
- Dependencies: Build is gated by `CONFIG_FUJITSU_ES`; debugfs code is always in the object list but internally compiled out under `CONFIG_DEBUG_FS`.
- Integration role: Defines the module composition and makes trace/debugfs support part of the driver build.
- Risks: None in logic; the main point is that tracing and debugfs are separate translation units, so tracepoint headers must remain include-safe.
- Study notes: This driver is split cleanly into control-plane (`fjes_main`), hardware/transport (`fjes_hw`), observability (`fjes_trace`, `fjes_debugfs`), and ethtool.
