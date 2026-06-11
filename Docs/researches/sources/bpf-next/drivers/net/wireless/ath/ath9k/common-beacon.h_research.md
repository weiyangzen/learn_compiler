# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-beacon.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-beacon.h`
Small shared header that forward-declares the common beacon helpers and their data types. Its role is to keep beacon-timer policy usable from both ath9k and shared/common code without duplicating declarations. Study note: the surface is intentionally narrow; the real contract lives in `struct ath_beacon_config` from `common.h`.
