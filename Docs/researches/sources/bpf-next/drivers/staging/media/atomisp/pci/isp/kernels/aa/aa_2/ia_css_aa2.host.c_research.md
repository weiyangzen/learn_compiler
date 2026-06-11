# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2.host.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2.host.c`
AA kernel host defaults only. Exposes `default_aa_config` and `default_baa_config`, both with `strength=8191` even though comments say the default should be `0`; that mismatch is the main study point. No encoder here because `ia_css_process_aa()` writes the DMEM field directly in generated code. Risk is semantic confusion between “effective default” and “documented default”.
