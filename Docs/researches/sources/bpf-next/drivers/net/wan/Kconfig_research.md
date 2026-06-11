# Research: sources/bpf-next/drivers/net/wan/Kconfig

Source group: `group-002716-7fd7e82cfeb8`
Grouped report: `Docs/researches/groups/group-002716-7fd7e82cfeb8_research.md`

## `sources/bpf-next/drivers/net/wan/Kconfig`
- **Purpose:** Kconfig menu for WAN drivers and the generic HDLC stack, including protocol subfeatures and individual hardware drivers.
- **Important symbols/config:** `config WAN` gates the subtree; `HDLC` is the base layer; protocol feature toggles include `HDLC_RAW`, `HDLC_CISCO`, `HDLC_FR`, `HDLC_PPP`, `HDLC_X25`; hardware drivers include `PCI200SYN`, `WANXL`, `PC300TOO`, `N2`, `C101`, `FARSYNC`, `FSL_QMC_HDLC`, `FSL_UCC_HDLC`, `SLIC_DS26522`, `IXP4XX_HSS`; `WANXL_BUILD_FIRMWARE` enables a firmware rebuild path.
- **Dependencies:** Mostly standard Kconfig dependency wiring: PCI/ISA/SPI/platform deps, optional `LAPB`/`X25`, and an included sub-Kconfig at `drivers/net/wan/framer/Kconfig`.
- **Integration role:** This file controls which WAN objects in `drivers/net/wan/Makefile` are built and documents module names for user-space/module-loader expectations.
- **Risks:** Some options expose build-only workflows (`WANXL_BUILD_FIRMWARE`) that require external toolchains/programs. The `HDLC_X25` dependency expression is subtle and is mirrored by a comment explaining why support may be disabled.
- **Study notes:** For this subset, the main tie-in is that `CONFIG_C101` enables `c101.o`, while `CONFIG_HDLC` is the foundational dependency for most legacy WAN drivers.
