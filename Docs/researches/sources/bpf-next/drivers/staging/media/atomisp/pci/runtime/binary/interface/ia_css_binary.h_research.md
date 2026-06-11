# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/binary/interface/ia_css_binary.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/binary/interface/ia_css_binary.h`
Primary public interface for ISP binary discovery and instantiated binary metadata. It defines binary modes/input-source kinds, descriptor structs (`ia_css_binary_descr`, `ia_css_binary`), default initializer macro, and APIs for init/uninit, fill/find, shading/grid queries, max VF width, ISP param destruction, and binary enumeration. Dependencies span frame/stream/types/metrics and ISP param host/CSS segment types, making this a central integration header. Study note: `ia_css_binary` caches a large amount of derived geometry and parameter memory bookkeeping, not just firmware identity.
