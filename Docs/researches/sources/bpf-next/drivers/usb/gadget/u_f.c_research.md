# Research: sources/bpf-next/drivers/usb/gadget/u_f.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/u_f.c`
- Purpose: tiny gadget utility exporting `alloc_ep_req()` for endpoint request allocation with a buffer.
- Important symbols/config: `alloc_ep_req()` allocates `usb_request`, sets `req->length` to aligned size for OUT endpoints via `usb_ep_align()`, allocates `req->buf`, and frees the request on buffer allocation failure.
- Dependencies/integration: depends on `usb_ep_alloc_request()` and endpoint descriptor direction; exported with `EXPORT_SYMBOL_GPL` for reuse by other gadget/function code.
- Risks: only allocates, does not provide paired free helper; assumes `ep->desc` is valid enough for `usb_endpoint_dir_out(ep->desc)`.
- Study notes: useful to remember the OUT-endpoint alignment behavior, which is the only nontrivial logic here.
