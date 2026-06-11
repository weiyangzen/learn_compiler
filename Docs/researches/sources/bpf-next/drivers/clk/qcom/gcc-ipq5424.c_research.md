# Research: sources/bpf-next/drivers/clk/qcom/gcc-ipq5424.c

Source group: `group-001132-04165eb14cae`
Grouped report: `Docs/researches/groups/group-001132-04165eb14cae_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-ipq5424.c`
Purpose: GCC driver for IPQ5424, serving the same role as the IPQ5332 file but for a different SoC layout. It registers clocks, resets, and interconnect-backed clock votes for `qcom,ipq5424-gcc`.

Important symbols/configuration:
- PLL roots: `gpll0`, `gpll2`, `gpll4`, plus derived `gpll0_div2`, `gpll0_out_aux`, `gpll2_out_main`. Compared with IPQ5332, naming is more direct and includes explicit post-divider tables such as `post_div_table_gpll2_out_main`.
- `gpll4` carries `CLK_IGNORE_UNUSED`, documenting an integration quirk: boot firmware uses it even though no in-kernel consumer is yet declared.
- Parent maps/data again define mux encodings; here they support four PCIe controllers, dual USB mock-UTMI sources, QUPv3 serial blocks, SDCC ICE, and LPASS/NoC clocks.
- Core rate generators: `gcc_pcie{0..3}_axi_{m,s}_clk_src`, `gcc_pcie_aux_clk_src`, `gcc_qupv3_{i2c,spi,uart}*`, `gcc_sdcc1_*`, `gcc_usb0_*`, `gcc_usb1_mock_utmi_clk_src`, `gcc_qpic_*`, `gcc_qdss_*`, `gcc_system_noc_bfdcd_clk_src`, `gcc_pcnoc_bfdcd_clk_src`, `gcc_lpass_*`.
- Pipe ingress from DT PHYs: `gcc_pcie{0..3}_pipe_clk_src` and `gcc_usb0_pipe_clk_src`.
- Export/descriptor tables: `gcc_ipq5424_clocks[]`, `gcc_ipq5424_resets[]`, `gcc_ipq5424_hws[]`, `icc_ipq5424_hws[]`, `gcc_ipq5424_desc`.

Dependencies:
- Same Qualcomm clock framework pieces plus `common.h`, and explicit reset DT bindings from `dt-bindings/reset/qcom,ipq5424-gcc.h`.
- DT clock bindings from `dt-bindings/clock/qcom,ipq5424-gcc.h` and ICC node IDs from `dt-bindings/interconnect/qcom,ipq5424.h`.
- ICC integration is broader than IPQ5332, covering four PCIe channels and LPASS-related NoC paths.

Integration role:
- Central clock/reset provider for PCIe0-3, QUPv3 serial engines, SDCC1/ICE, USB0/USB1 support clocks, QPIC, NSS, LPASS, UNIPHY0-2, QDSS, and NoC fabrics.
- Exposes both block resets and a large set of `*_ARES`/bit resets, including PCIe sticky resets and subsystem debug/WCSS/Q6 reset bits.
- Provides ICC clock bindings so interconnect performance votes can translate into enabling the correct GCC bus/interface clocks.

Risks:
- This file mixes several naming domains (`CNOC`, `SNOC`, `ANOC`, `NSSNOC`, `UNIPHY`, `QUPV3`); mistakes are likely when mapping a consumer to the right bus clock.
- `gcc_usb0_pipe_clk` uses `halt_reg = 0x2c054`, the same register used by `gcc_usb0_mock_utmi_clk`; that may be correct for this hardware, but it is a spot worth double-checking because shared registers make review harder.
- `gcc_uniphy_sys_clk_src` uses `cmd_rcgr = 0x17090`, a register range also used in nearby NSS/UNIPHY logic; the placement is unusual enough to warrant careful cross-checking during bring-up.
- The reset table is very large and heterogeneous; consumers depend on exact bit semantics, so maintenance errors can create hard-to-debug boot failures.
- `gpll4` being forced on with `CLK_IGNORE_UNUSED` is a deliberate workaround; future cleanup must ensure a real consumer exists before removing it.

Study notes:
- Compared with IPQ5332, this SoC adds more PCIe lanes/controllers, a second USB mock-UTMI path, and richer QUPv3/LPASS coverage.
- The quickest way to understand it is to group by subsystem: PCIe0-3, QUPv3, storage, USB, debug, NoC/NSS.
- As with IPQ5332, the real exported interface is the descriptor tables, not the individual struct declarations.
- The probe path is minimal; all hardware behavior is encoded in the static clock/reset/interconnect metadata.
