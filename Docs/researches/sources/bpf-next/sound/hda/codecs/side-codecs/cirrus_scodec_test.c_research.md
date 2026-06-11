# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cirrus_scodec_test.c

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cirrus_scodec_test.c`
KUnit coverage for `cirrus_scodec_get_speaker_id()`, using `faux_device`, a synthetic GPIO chip, software nodes, and parameterized cases over amp count, GPIOs per amp, and shared-GPIO layouts. Important helpers are the fake GPIO driver, `cirrus_scodec_test_set_spkid_swnode()`, `cirrus_scodec_test_spkid_parse()`, and the `KUNIT_ARRAY_PARAM` setup that exercises many packing patterns. Dependencies are KUnit, faux-device infrastructure, software-node GPIO property wiring, and the exported Cirrus helper. Study note: this file documents the intended `"spk-id-gpios"` semantics more clearly than the library itself; risk is that only the shared helper is tested, not the duplicate implementation in `cs35l41_hda.c`.
