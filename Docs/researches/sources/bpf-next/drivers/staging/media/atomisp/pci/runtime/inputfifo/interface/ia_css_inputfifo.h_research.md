# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/inputfifo/interface/ia_css_inputfifo.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/inputfifo/interface/ia_css_inputfifo.h`
- Declares host helpers that inject synthetic or file-backed pixel streams into the input network/MIPI emulation path.
- Main API: send a whole frame, explicit start/line/end streaming, and metadata/embedded-line injection.
- Integration note: consumers provide already formatted 16-bit tokenized pixel data plus `atomisp_input_format` and `two_ppc` mode; the implementation handles token transport, not pixel repacking.
