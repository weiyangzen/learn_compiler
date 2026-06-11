# Research: sources/bpf-next/samples/coresight/coresight-cfg-sample.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/coresight/coresight-cfg-sample.c`
- Purpose: sample module that registers an alternate CoreSight configuration set named `autofdo2`.
- Key symbols: `afdo2_ref_names[]` references the `"strobing"` feature; `afdo2_presets` provides four `(window, period)` parameter tuples; `cscfg_sample_init()` calls `cscfg_load_config_sets(sample_cfgs, sample_feats, &mod_owner)`.
- Dependencies/integration: relies on internal CoreSight config loader APIs and module ownership metadata via `struct cscfg_load_owner_info`.
- Risks/study notes: `sample_feats[]` is `NULL`-only, so this sample assumes referenced features already exist elsewhere; useful mainly to study config description layout rather than feature implementation.
