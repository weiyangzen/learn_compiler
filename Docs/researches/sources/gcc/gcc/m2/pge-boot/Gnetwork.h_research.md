# Research: sources/gcc/gcc/m2/pge-boot/Gnetwork.h

## Purpose
This header exposes minimal network byte-order conversion functions to gm2 code. It is a very small portability layer over `htons` and `htonl`-style behavior.

## Important APIs/Data Structures
The only exports are `network_htons` and `network_htonl`. No implementation file is present in the allowed subset, and no data structures are defined beyond the usual `PROC` wrapper boilerplate.

## Control Flow
The intended use is direct functional conversion from host-order integers to network order. There is no lifecycle, error handling, or state.

## Dependencies
The header is self-contained except for the shared linkage macros. It does not include socket headers or declare ntoh variants in this subset.

## Integration Points
This interface would let gm2 code perform protocol serialization without direct dependency on host networking headers. In the listed files, it remains only a declaration surface.

## Risks
Without the implementation, endianness behavior and any availability constraints cannot be verified. The absence of reverse conversions (`ntohs`, `ntohl`) also means the network API surface is incomplete in this subset.

## Test/Build Signals
Only declaration-level checks are possible here. Full validation would require the missing implementation and tests on known-endian values.
