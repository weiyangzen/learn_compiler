# Research: sources/bpf-next/include/linux/platform_data/mmc-sdhci-s3c.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mmc-sdhci-s3c.h`
Purpose: Samsung SDHCI platform data. Key symbols: `enum cd_types`, `struct s3c_sdhci_platdata` with width/capabilities/pm caps, external card-detect init-cleanup hooks, GPIO CD settings, and `cfg_gpio`. Integration role is telling the sdhci-s3c driver how card-detect and pinmux are wired. Risks/study: external-CD mode requires callback infrastructure with a driver-supplied notifier, so lifecycle mismatches are possible.
