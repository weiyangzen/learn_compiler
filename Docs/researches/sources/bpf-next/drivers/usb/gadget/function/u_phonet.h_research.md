# Research: sources/bpf-next/drivers/usb/gadget/function/u_phonet.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_phonet.h`
- Purpose: public interface for Phonet gadget support plus its option struct.
- Key symbols: `struct f_phonet_opts` is minimal: `func_inst`, `bound`, `net`. Exported helpers cover setup, gadget association, registration, and cleanup.
- Dependencies: USB composite, USB CDC, and networking types.
- Integration role: mirrors the Ethernet helper pattern but for the Phonet protocol.
- Risks: no locking/refcount fields are visible in the option struct, so lifecycle management is simpler but more manual.
- Study notes: compared with the Ethernet option headers, this interface is intentionally small and function-specific.
