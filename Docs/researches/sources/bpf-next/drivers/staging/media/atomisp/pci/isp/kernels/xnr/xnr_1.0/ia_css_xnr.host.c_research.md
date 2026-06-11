# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr.host.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr.host.c`
Implements XNR 1.0 config and table encoding. `default_xnr_config.threshold` is 6400 host-side; `ia_css_xnr_table_vamem_encode()` memcpy’s table contents into VAMEM params, while `ia_css_xnr_encode()` quantizes the threshold to ISP YUV bit depth. Debug for the table is a no-op, config debug prints threshold. Risk/study note: table copy assumes exact compatible layout/size, and the table-debug stub suggests limited observability.
