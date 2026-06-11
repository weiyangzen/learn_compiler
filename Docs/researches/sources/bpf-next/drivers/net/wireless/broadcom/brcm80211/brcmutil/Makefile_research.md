# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmutil/Makefile

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmutil/Makefile`
- Purpose: Kbuild fragment for the shared Broadcom utility library.
- Key symbols/configuration: adds `-I $(src)/../include`; builds `brcmutil.o` from `utils.o` and `d11.o` when `CONFIG_BRCMUTIL` is enabled.
- Dependencies/integration: this is the common utility layer consumed by Broadcom wireless drivers under `brcm80211`.
- Risks/study notes: include-path injection shows the utilities are tightly coupled to the shared `include/` directory rather than self-contained.
