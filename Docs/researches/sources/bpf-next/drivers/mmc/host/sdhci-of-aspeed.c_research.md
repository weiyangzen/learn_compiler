# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-aspeed.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-aspeed.c`
- Purpose: ASPEED SD controller + per-slot SDHCI child driver pair; parent owns shared controller registers/clock/reset, child drivers implement slot-specific SDHCI behavior including bus width control, clock divider selection, capability mirroring, and AST2600 phase tap programming.
- Important symbols/configuration: `struct aspeed_sdc` is shared parent state; `struct aspeed_sdhci` stores slot-local metadata, width mask, phase map, and platform data; `aspeed_sdhci_phase_to_tap()` converts requested phase degrees into tap/invert encoding; AST2600 phase descriptor tables map slot fields in `ASPEED_SDC_PHASE`. `ast2400_sdhci_pdata` vs `ast2600_sdhci_pdata` differ mainly in divider semantics and phase support.
- Dependencies: SDHCI platform layer, OF child-platform creation, clock/reset frameworks, MMC DT phase parsing. Test file is included conditionally at build time.
- Integration role: parent `aspeed_sdc_probe()` enables shared clock/reset, maps controller registers, and instantiates child slot devices from DT. Child `aspeed_sdhci_probe()` identifies slot by resource offset, mirrors selected capabilities into parent registers, enables per-slot clock, parses MMC properties/clock phases, then adds the SDHCI host.
- Risks: slot identification depends on fixed 0x100 spacing from parent resource start; malformed resources break probing. Capability updates are written through “mirror” registers derived from slot index, so wrong slot math corrupts sibling configuration. Phase tap conversion uses a fixed measured max delay constant and clamps aggressively; timing portability is sensitive to silicon assumptions.
- Study notes: there are two register planes: standard SDHCI per slot and shared ASPEED SDC registers. The child driver overrides `read_l` for active-high card detect quirk and overrides clock programming to match AST divider hardware behavior.
