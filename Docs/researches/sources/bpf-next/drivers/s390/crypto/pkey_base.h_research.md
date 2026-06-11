# Research: sources/bpf-next/drivers/s390/crypto/pkey_base.h

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_base.h`
- Purpose: shared definitions for the pkey base/API/handler modules.
- Important symbols: buffer size constants, internal token layouts (`protkeytoken`, `protaeskeytoken`, `clearkeytoken`), keytype/size helper inlines, `struct pkey_handler`, and declarations for all handler dispatch APIs.
- Dependencies: s390 debug and pkey ABI headers.
- Integration role: common contract for core and provider modules; also defines the internal token representations some ioctls synthesize before dispatching to handlers.
- Risks: helper functions encode key-type assumptions directly; token structs are packed ABI-sensitive layouts and must match provider expectations.
- Study notes: this header is the quickest way to see which provider operations exist and how the core expects handlers to classify keys.
