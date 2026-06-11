# Research: sources/bpf-next/security/integrity/ima/ima_template_lib.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/ima/ima_template_lib.c`
- Purpose: core IMA template-field library for serializing, parsing, and rendering measurement fields such as digests, names, signatures, inode metadata, and protected xattrs.
- Important symbols: `ima_write_template_field_data()` allocates/stores field payloads; `ima_show_template_*()` choose ASCII vs binary encodings; `ima_parse_buf()` walks length-prefixed field blobs with optional `len_mask` and enforcement flags; `ima_eventdigest_*_init()` build old, `ng`, and `ngv2` digest formats; `ima_eventname_*_init()`, `ima_eventsig_init()`, `ima_eventmodsig_init()`, inode/xattr initializers populate concrete template fields.
- Dependencies/config: relies on global IMA state and helpers from `ima.h`/integrity code such as `ima_canonical_fmt`, `ima_hash_algo`, `hash_algo_name[]`, `hash_digest_size[]`, `ima_calc_file_hash()`, `ima_calc_boot_aggregate()`, `ima_get_modsig_digest()`, EVM xattr readers, and VFS xattr APIs.
- Integration role: this is the formatting boundary between runtime integrity events and the measurement list / binary template ABI; digest prefix formats and canonical endianness directly affect userspace parsers.
- Risks/study notes: string fields replace spaces with `_`, which is deliberate but lossy; `ima_eventdigest_init_common()` embeds metadata as `<type>:<algo>:\0<digest>` and show code depends on that exact layout; several init helpers return `0` for “field absent” rather than hard failure, so callers must distinguish empty field from error paths carefully.
