# Research: sources/bcc/src/cc/frontends/clang/frontend_action_common.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/frontends/clang/frontend_action_common.h`
Purpose: tiny compatibility shim for source-location access. It defines `GET_BEGINLOC(E)` and `GET_ENDLOC(E)` as wrappers around Clang APIs, gated only by the included LLVM config header. Integration role: avoids sprinkling raw location accessor names through the frontend implementations. Risk is low; it mainly localizes churn if Clang APIs change.
