# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-common.h

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-common.h`
- Central shared definition header for the MT8192 AFE driver: enumerates MEMIFs, DAIs, IRQ IDs, MCK IDs, MTKAIF protocol variants, and the private per-device state struct.
- Important symbols: `struct mt8192_afe_private` carries clock/regmap handles, per-DAI `dai_on[]` and `dai_priv[]`, MTKAIF calibration/config state, and cached MCK rates.
- Dependencies: pulls in Mediatek AFE base types and `mt8192-reg.h`; all implementation files in this subset depend on it.
- Integration role: this is the cross-file state schema. The platform probe allocates it, clock/GPIO code populates infrastructure members, and each DAI file stores its own private config through `dai_priv[]`.
- Risks: `dai_priv[]` is an untyped `void *` registry keyed by DAI IDs, so correctness depends on every caller using the right ID and struct type.
- Study note: the enum layout intentionally places DAI IDs after MEMIF IDs, which lets the same rate-transform and routing code switch on a single integer namespace.
