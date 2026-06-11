# Research: sources/bpf-next/drivers/clk/qcom/videocc-kaanapali.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-kaanapali.c`
Purpose: Kaanapali video clock controller with four PLLs and several parallel MVS subdomains (`mvs0`, `mvs0a`, `mvs0b`, `mvs0c`, plus VPP blocks).

Important symbols/configuration: `video_cc_pll0..3` feed separate RCGs for the different MVS pipelines. `video_cc_mvs0_freerun_clk` is a `clk_mem_branch`, which adds memory-enable/ack handling around a normal branch gate. Multiple GDSCs represent the main MVS, VPP0/VPP1, MVS0A, and MVS0C power islands. `clk_kaanapali_regs_configure()` sets a sync bit in `0x9f24` and programs `ACCU_CFG_MASK` across several CFG3 registers per hardware recommendation.

Dependencies/integration: Uses the full QCOM CC stack: alpha PLLs, GDSCs, resets, RPM-backed probing, and driver-data callbacks for critical CBCRs and custom register initialization.

Risks: This is one of the denser visible files. Correctness depends on aligning each clock with the right PLL domain and GDSC parentage. The custom config hook is opaque without hardware docs. `clk_mem_branch` is less common than plain branches, so debugging freerun-clock behavior requires understanding both branch and memory-ack semantics.

Study notes: Study this file for advanced QCOM CC idioms: multiple performance PLLs in one controller, memory-backed branches, and early register conditioning for power-domain handshake timing.
