# Research: sources/bpf-next/samples/Kconfig

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/Kconfig`
Top-level Kconfig menu for kernel `samples/`, declaring many per-sample booleans/tristates, dependency gates, help text, and nested `source` includes for Rust and DAMON sample submenus. Important symbols are the `SAMPLE_*` options plus capability flags like `HAVE_SAMPLE_FTRACE_DIRECT`; build/install-sensitive samples often depend on `CC_CAN_LINK`, `HEADERS_INSTALL`, or `m`. Integration-wise this is the configuration switchboard that decides which sample code even enters Kbuild. Risk is dependency skew: several samples are userspace tools, some are modules only, and help text documents behavior assumptions that Makefiles rely on.
