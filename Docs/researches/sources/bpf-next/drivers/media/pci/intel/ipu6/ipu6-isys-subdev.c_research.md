# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.c`
- Purpose: generic V4L2-subdev helpers for IPU6 ISYS bridge-style entities, especially format/routing state and media-bus code utilities.
- Key symbols/config: `ipu6_isys_mbus_code_to_bpp()` and `...to_mipi()` translate media-bus codes into bit-depth / CSI-2 DT values; `ipu6_isys_subdev_set_fmt()` clamps dimensions, validates supported codes, mirrors sink format to the opposite source route, and resets crop; `subdev_set_routing()` installs a default 1:1 route with a canned format.
- Dependencies/integration/risks: depends on V4L2 streams-aware state APIs and route lookup helpers; `ipu6_isys_get_src_stream_by_src_pad()` is used elsewhere to recover stream IDs from routing state; unsupported codes trigger `WARN_ON`, so unknown sensor formats are treated as driver bugs rather than soft negotiation failures.
