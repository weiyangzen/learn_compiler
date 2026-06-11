# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf.host.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf.host.h`
Declares the VF host API: downscale computation, ISP config translation, and binary-aware configuration. It depends on frame/public binary types plus VF param/type headers, so it is the public entry for consumers like binary setup code. Study note: the key contract is that `vf_info` may be both input and output, since configuration mutates its bit depth later.
