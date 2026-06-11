# Research: sources/bpf-next/drivers/usb/gadget/function/u_tcm.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_tcm.h`
- Purpose: option/state definition for target core module (TCM) gadget functions.
- Key symbols: `struct f_tcm_opts` stores optional dependent module tracking, readiness/attach booleans, a dependency mutex, and register/unregister callbacks for legacy usage.
- Dependencies: USB composite and Linux module types.
- Integration role: allows a gadget function instance to coordinate with another module whose presence/refcount governs whether attachment is allowed.
- Risks: comments explicitly say programmatic users must set the register/unregister callbacks themselves; leaving them unset in the wrong path would break legacy removal/probe behavior.
- Study notes: this header is more about cross-module lifetime coordination than USB transport configuration.
