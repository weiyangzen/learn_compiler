# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/tag.c

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/tag.c`
Implements tag descriptor construction and 32-bit encoding. `sh_css_create_tag_descr` just fills `struct sh_css_tag_descr`; `sh_css_encode_tag_descr` computes sign bits, enforces `exp_id` exclusivity via `assert`, and packs either capture fields or exposure ID using `TAG_*` shifts. Risks: values are silently truncated to 8 bits, and the final packing uses `skip << TAG_OFFSET_SHIFT` and `offset << TAG_SKIP_SHIFT`, which is either a non-obvious convention or a likely field-swap bug worth verifying.
