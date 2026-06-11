# Research: sources/bpf-next/drivers/net/wan/Makefile

Source group: `group-002716-7fd7e82cfeb8`
Grouped report: `Docs/researches/groups/group-002716-7fd7e82cfeb8_research.md`

## `sources/bpf-next/drivers/net/wan/Makefile`
- **Purpose:** Kbuild manifest for WAN networking drivers, mapping Kconfig symbols to built objects and defining the optional `wanxl` firmware build pipeline.
- **Important symbols/config:** `obj-$(CONFIG_...)` lines map feature flags to objects; `obj-y += framer/` always descends into the framer subdir; `clean-files := wanxlfw.inc` and the `wanxlfw.*` rules generate embedded firmware when `CONFIG_WANXL_BUILD_FIRMWARE=y`.
- **Dependencies:** Uses standard Kbuild helpers like `if_changed`, `if_changed_dep`, tool variables `CC`/`LD`, and an optional cross-toolchain via `CROSS_COMPILE_M68K = m68k-linux-gnu-`.
- **Integration role:** Build-time companion to `Kconfig`: `CONFIG_C101` maps to `c101.o`, `CONFIG_HDLC` to `hdlc.o`, etc. The firmware subrules ensure `wanxl.o` depends on a generated include file.
- **Risks:** The `wanxl` firmware path depends on `hexdump`, `sed`, and m68k tool availability; failures there are build-environment issues rather than code issues. Always-recursed `framer/` means that subtree’s own Makefile/Kconfig control actual object selection.
- **Study notes:** The only nontrivial logic here is the conditional firmware-generation chain: `wanxlfw.S` -> `wanxlfw.o` -> `wanxlfw.bin` -> `wanxlfw.inc`.
