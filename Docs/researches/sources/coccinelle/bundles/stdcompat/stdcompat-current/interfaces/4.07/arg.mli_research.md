# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/arg.mli

## Purpose
This interface file declares command-line option specifications and parsing entry points. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type spec = | Unit of (unit -> unit) | Bool of (bool -> unit) | Set of bool ref | Clear of bool ref | String of (string -> unit) | Set_strin...`; `type key = string`; `type doc = string`; `type usage_msg = string`; `type anon_fun = string -> unit`
- Exposed exceptions: `exception Help of string`; `exception Bad of string`
- Representative exports: `type spec = | Unit of (unit -> unit) | Bool of (bool -> unit) | Set of bool ref | Clear of bool ref | String of (string -> unit) | Set_strin...`; `type key = string`; `type doc = string`; `type usage_msg = string`; `type anon_fun = string -> unit`; `val parse : (key * spec * doc) list -> anon_fun -> usage_msg -> unit`; `val parse_dynamic : (key * spec * doc) list ref -> anon_fun -> usage_msg -> unit`; `val parse_argv : ?current:int ref -> string array -> (key * spec * doc) list -> anon_fun -> usage_msg -> unit`

## Control Flow
- There is little internal branching visible in the signature; the main sequencing comes from callers choosing which entry point to invoke and from runtime services behind external or aliased definitions.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- immutable string values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.

## Risks
- The file exposes exceptions in its API surface; consumers need explicit handling paths for failure cases rather than assuming total functions.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
