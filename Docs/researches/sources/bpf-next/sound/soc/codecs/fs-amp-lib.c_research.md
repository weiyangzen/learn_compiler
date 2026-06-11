# Research: sources/bpf-next/sound/soc/codecs/fs-amp-lib.c

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/fs-amp-lib.c`
- Common firmware loader/parser for FourSemi amplifiers. It requests a binary firmware blob, copies it into managed memory, verifies CRC and chip ID, parses table indices, and materializes scene metadata.
- The parser walks `fs_fwm_header -> fs_fwm_table -> fs_fwm_index` structures, stores table pointers by `FS_INDEX_*`, then builds `struct fs_amp_scene` entries with name/register/model/effect pointers. `fs_print_firmware_info()` reports project/device/date strings from the parsed string table.
- Integration role is shared infrastructure for higher-level amp drivers such as `fs210x.c`, which consume parsed scenes and tables instead of embedding tuning in code.
- Risks/study notes: offset validation is local and partial, not a full firmware-size bounds audit; scene parsing assumes required tables exist and are internally consistent; CRC is computed starting at `hdr->crc_size`, so firmware layout must match this exact ABI.
