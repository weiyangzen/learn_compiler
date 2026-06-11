# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/properties.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/properties.c`
- Purpose: typed property get/set helpers on top of the Wilco mailbox property message format.
- Important symbols: `ec_property_request/response`; `send_property_msg()` validates echoed op and property ID; exported helpers `wilco_ec_get_property()`, `wilco_ec_set_property()`, and byte-sized wrappers.
- Dependencies/config: Wilco mailbox API, unaligned LE32 helpers, property message definitions from `wilco-ec.h`.
- Integration role: library-like support for other Wilco drivers needing property access.
- Risks: no explicit bound check against `prop_msg->length` before `memcpy()` in set path beyond struct field capacity assumptions; get path trusts EC-provided `rs.length` for copy length.
- Study notes: property IDs are serialized little-endian into a 4-byte array, not host-endian integers on-wire.
