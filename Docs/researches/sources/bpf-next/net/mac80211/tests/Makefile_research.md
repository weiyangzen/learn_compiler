# Research: sources/bpf-next/net/mac80211/tests/Makefile

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/tests/Makefile`
- Purpose: registers the mac80211 KUnit objects and gates the combined test module on `CONFIG_MAC80211_KUNIT_TEST`.
- Important symbols/configuration: `mac80211-tests-y += module.o util.o elems.o mfp.o tpe.o chan-mode.o s1g_tim.o`; `obj-$(CONFIG_MAC80211_KUNIT_TEST) += mac80211-tests.o`.
- Dependencies/integration: integrates with kbuild’s composite-object mechanism; each listed source contributes to a single `mac80211-tests.o` test module.
- Risks: missing a file here silently drops a test from the built module; ordering is usually not semantically important, but the object list defines what is linked.
- Study notes: use this file as the inventory of KUnit coverage visible in this subset.
