# Research: sources/bpf-next/sound/soc/sof/intel/hda-mlink.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-mlink.c`
- Purpose/Integration: Implements SOF-facing management for HDA multi-link and alternate links behind `CONFIG_SND_SOC_SOF_HDA_MLINK`: link enumeration, sublink power sequencing, interrupt/sync/offload control, SoundWire-specific helpers, and mic-privacy state handling. It populates `bus->hlink_list` via `hda_bus_ml_init()` and exports the EML API used by newer ACE/LNL/NVL SoundWire paths.
- Key symbols/deps/risks/study notes: `struct hdac_ext2_link` extends `hdac_ext_link` with alternate-link metadata, per-sublink refcounts, register base offsets, mutex, and `mic_privacy_mask`; `hdaml_lnk_enum()` decodes `LCAP/LEPTR`; power helpers poll `LCTL` CPA/SPA bits; sync helpers operate on `LSYNC`; SoundWire helpers expose `LSDIID` and `PCMSyCM` mapping. Risks: unsupported `LEPTR` IDs fail probe, refcount underflow is not guarded, unlocked APIs rely on external locking discipline, and mic-privacy mask validation uses `__fls(mask) > slcount`, which is easy to misread when auditing off-by-one behavior.
