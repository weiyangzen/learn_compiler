# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/acpi.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/acpi.c`
- Purpose: ACPI-based board data extraction for `brcmfmac`.
- Important symbols: `brcmf_acpi_probe()` reads the `module-instance` ACPI property to derive `settings->board_type` as `apple,<instance>`, and evaluates ACPI method `RWCV` to derive a 2-byte `antenna_sku`.
- Dependencies/integration: depends on ACPI core APIs and writes into `struct brcmf_mp_device` settings consumed later by firmware/board selection code.
- Risks: ACPI object typing and buffer length are only minimally validated; only two bytes of `RWCV` are preserved, so longer payload semantics are ignored here.
- Study notes: this is narrow platform glue, mainly for Apple/Asahi-style firmware naming.
