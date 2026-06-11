# Research: sources/bpf-next/drivers/thunderbolt/test.c

Source group: `group-003371-a175a2a4f3a5`
Grouped report: `Docs/researches/groups/group-003371-a175a2a4f3a5_research.md`

## `sources/bpf-next/drivers/thunderbolt/test.c`
- Purpose: KUnit coverage for Thunderbolt path walking, tunnel construction, DMA matching, credit allocation, and property-directory parsing/formatting/copying.
- Important symbols/helpers: synthetic topology builders `alloc_switch()`, `alloc_host()`, `alloc_dev_default()`, USB4 variants, and many `tb_test_*` cases. Shared expectation structs `port_expectation` and `hop_expectation` make path assertions explicit.
- Dependencies: KUnit, `linux/idr.h`, and driver interfaces from `"tb.h"` and `"tunnel.h"` such as `tb_path_alloc()`, `tb_tunnel_alloc_*()`, `tb_tunnel_match_dma()`, `tb_property_parse_dir()`, `tb_next_port_on_path()`.
- Integration role: executable specification for routing semantics, bonded vs non-bonded lane selection, tunnel path length/composition, and credit accounting across PCIe/DP/USB3/DMA. It also validates the XDomain-style property block parser/formatter using `root_directory`.
- Risks/gaps: tests use hand-built fake switches/ports and direct field initialization, so they validate algorithmic behavior more than real hardware side effects. Coverage shown here is strong for topology logic and credits, but not for TMU or tracepoints.
- Study notes: this file is the best high-level guide to expected tunnel/path behavior. The route constants (`0x301`, `0x503070701`, etc.) are especially useful for understanding how route encoding maps to tree topology.
