# Chunk Research: chunk_6bba377228b0_0002

Source path: `sources/cmake/Utilities/cmexpat/lib/xmlparse.c`
Line range: 7411-9216

## Overview

This chunk is the utility tail of Expat's `xmlparse.c`. It begins inside the body of `setContext` and then defines DTD lifecycle/copy helpers, the internal open-addressed hash table, string-pool allocation routines, content-model scaffold conversion, parser-root lookup, XML_GE accounting/entity debug helpers, byte-printing support for diagnostics, and environment-variable debug-level parsing.

The code is mostly private static infrastructure. The only non-static visible functions in this range are `testingAccountingGetCountBytesDirect`, `testingAccountingGetCountBytesIndirect`, and, under `XML_GE == 1`, `unsignedCharToPrintable`.

## APIs

- `setContext` tail, lines 7411-7466: parses an external-entity context string. Entity names separated by `CONTEXT_SEP` are looked up in `dtd->generalEntities` and marked `open`; namespace prefix bindings of the form `prefix=uri` or `=uri` are recreated with `addBinding` into `parser->m_inheritedBindings`.
- `normalizePublicId`, lines 7468-7487: normalizes an XML public identifier in place by folding spaces, CR, and LF to single spaces and trimming a trailing space.
- `dtdCreate`, `dtdReset`, `dtdDestroy`, lines 7489-7587: allocate, reset, and free the parser's `DTD` object, including hash tables, pools, default prefix state, content-model scaffold state, and XML_DTD parameter-entity fields.
- `dtdCopy`, lines 7592-7726: deep-copies prefixes, attribute IDs, element types/default attributes, and entity tables from an old DTD into an already initialized new DTD. It intentionally shallow-copies content-model scaffold pointers and counters.
- `copyEntityTable`, lines 7728-7789: copies one entity hash table, preserving external entity `systemId`, `base`, `publicId`, `notation`, and internal entity text fields. It caches repeated `base` strings during copy.
- Hash helpers, lines 7791-7956: `keyeq`, `keylen`, `copy_salt_to_sipkey`, `hash`, `lookup`, and hash-table init/clear/destroy/iterator functions implement SipHash-keyed lookup over `HASH_TABLE`.
- String pool helpers, lines 7958-8206: initialize, clear, destroy, append converted bytes, copy XML strings, store zero-terminated converted strings, compute safe block allocation sizes, and grow/reuse pool blocks.
- Content model helpers, lines 8208-8433: `nextScaffoldPart` appends a `CONTENT_SCAFFOLD` node and links it into its parent; `build_model` converts the scaffold tree into a public `XML_Content` array plus inline name strings; `getElementType` interns an element name and initializes namespace prefix metadata.
- `copyString`, lines 8435-8454: mallocs a parser-owned copy of a NUL-terminated `XML_Char` string.
- XML_GE accounting and entity debug helpers, lines 8456-8654: calculate input amplification, report accounting stats/diffs, update direct/indirect byte counts, expose testing counters, and track entity open/close depth.
- `getRootParserOf`, lines 8656-8669: walks `m_parentParser` to the root parser and optionally returns the nesting distance.
- `unsignedCharToPrintable`, lines 8671-9197 under `XML_GE == 1`: maps all 256 byte values to printable diagnostic strings.
- `getDebugLevel`, lines 9199-9216: reads an environment variable with `getenv`/`strtoul`, returning the default for unset, invalid, or partially parsed values.

## Control Flow

`setContext` scans the context string with `context` and `s`. Separator or NUL terminates a buffered entity name and causes a non-creating lookup; `=` switches into namespace binding mode, resolves or creates the `PREFIX`, copies the URI to `m_tempPool`, and calls `addBinding`; otherwise characters accumulate in the temporary pool.

DTD lifecycle flow is linear: creation initializes all tables and pools, reset first frees per-element `defaultAtts`, clears tables and pools for reuse, then resets scaffold and processing flags, and destroy frees the same resources permanently. `dtdDestroy` frees `scaffIndex` and `scaffold` only for document-entity DTDs, matching the external-parameter-entity sharing model outside this chunk.

`dtdCopy` runs in table order: prefixes first, then attributes, then elements/default attributes, then general and parameter entity tables. Attribute and element pointer fields are re-resolved through the new tables with `lookup(..., createSize=0)` after copied names have been inserted. Scaffold fields are copied by pointer, not rebuilt.

`lookup` lazily allocates a 64-slot table, probes with a SipHash-derived initial index and odd double-hash step, returns an existing entry on key equality, and grows when the table is half full. Growth allocates a doubled vector, rehashes existing `NAMED` pointers, frees the old vector, then inserts the new zeroed object.

String-pool flow is append-oriented. `poolClear` moves active blocks to `freeBlocks`; `poolGrow` first reuses a free block if possible, otherwise reallocates the current first block when the current string starts at that block, or allocates a new larger block and copies the pending string fragment. `poolFinish` and `poolDiscard` are macros outside this range that commit or rewind the current pending string.

`nextScaffoldPart` lazily allocates `scaffIndex`, grows `scaffold` as needed, appends a zeroed node, and if inside a nested group links the new node as the parent's first/last child or next sibling. `build_model` then avoids recursion by storing pending source scaffold indices in the `numchildren` field of the output array until each destination slot is processed.

Accounting control first ignores token kinds whose `after` pointer may be invalid, then skips already accounted bytes, resolves the root parser, chooses the direct or indirect counter, checks for counter overflow, adds `after - before`, computes amplification, and returns whether the activation threshold or amplification limit still tolerates the input.

## State

Major state mutated by this chunk includes:

- `parser->m_tempPool` while reconstructing contexts and names.
- `parser->m_inheritedBindings` via `addBinding` in `setContext`.
- `ENTITY.open` flags for general entities restored from context.
- `DTD` tables: `generalEntities`, `paramEntities`, `elementTypes`, `attributeIds`, and `prefixes`.
- `DTD` pools: `pool` for persistent names/defaults and `entityValuePool` for entity value storage.
- `DTD` scaffold fields: `scaffold`, `scaffIndex`, `scaffCount`, `scaffSize`, `scaffLevel`, `contentStringLen`, and `in_eldecl`.
- `HASH_TABLE` state: `v`, `size`, `power`, `used`, and its allocator owner `parser`.
- `STRING_POOL` state: active `blocks`, reusable `freeBlocks`, and current string pointers `start`, `ptr`, and `end`.
- Root parser XML_GE state: `m_accounting.countBytesDirect`, `m_accounting.countBytesIndirect`, and `m_entity_stats` counters/depths.

Memory ownership is split deliberately. Hash-table entries are allocated with the table's stored parser allocator and freed by table clear/destroy. Persistent DTD strings live in DTD pools. `build_model` allocates with `parser->m_mem.malloc_fcn` rather than `MALLOC` so callers using `XML_FreeContentModel`, plain `free`, or the configured free function remain compatible. `dtdCopy` deep-copies most DTD-owned data but shares scaffold arrays with the old DTD.

## Dependencies

This chunk depends on earlier declarations for `XML_ParserStruct`, `DTD`, `ENTITY`, `PREFIX`, `ATTRIBUTE_ID`, `ELEMENT_TYPE`, `DEFAULT_ATTRIBUTE`, `CONTENT_SCAFFOLD`, `HASH_TABLE`, `STRING_POOL`, `BLOCK`, `ACCOUNTING`, `ENTITY_STATS`, and `enum XML_Account`.

It calls or uses helpers/macros defined outside this range: `MALLOC`, `REALLOC`, `FREE`, `poolAppendChar`, `poolStart`, `poolLength`, `poolDiscard`, `poolFinish`, `addBinding`, `setElementTypePrefix`, `XmlConvert`, `get_hash_secret_salt`, `sip24_init`, `sip24_update`, `sip24_final`, `XML_T`, `ASCII_EQUALS`, `CONTEXT_SEP`, `INIT_BLOCK_SIZE`, `INIT_SCAFFOLD_ELEMENTS`, `XML_TOK_*`, and format macros such as `EXPAT_FMT_ULL`.

Important caller dependencies visible from cross-references outside the chunk:

- Parser creation initializes DTDs with `dtdCreate`, copies encoding names with `copyString`, and reads debug levels with `getDebugLevel`.
- External entity parser creation uses `dtdCopy` and `setContext`; comments outside this chunk state the new parser shares the old hash salt so copied/new tables can be looked up consistently.
- Parser reset and free call `dtdReset` and `dtdDestroy`.
- Prolog/entity parsing calls `normalizePublicId`, `getElementType`, `nextScaffoldPart`, and `build_model`.
- Content/prolog/entity processors call `accountingDiffTolerated`; entity expansion paths call `entityTrackingOnOpen` and `entityTrackingOnClose`.

Preprocessor dependencies matter. XML_DTD adds parameter-entity table handling and shared-DTD behavior. XML_GE gates accounting, entity tracking, testing counter accessors, and `unsignedCharToPrintable`. XML_UNICODE changes entity debug output to hide the raw entity name.

## Risks

- `setContext` starts before this chunk, so the initial setup and complete context-string contract are cross-chunk. Misunderstanding the context format could corrupt inherited namespace bindings or leave entity `open` flags wrong.
- `dtdCopy` uses `oldParser` for `lookup` into new tables. This is intentional because external entity parser creation preserves the hash salt, but changing parser/hash-salt sequencing outside this chunk would break lookups.
- `dtdCopy` shallow-copies scaffold pointers; `dtdDestroy` only frees scaffold storage for document-entity DTDs. Any ownership change outside this chunk risks leaks or double frees.
- Several copy paths return failure after partial allocation. Cleanup is delegated to callers that destroy the partially built parser/DTD; callers must continue to do that.
- `lookup` relies on table sizes being powers of two and on the probe step fitting in `unsigned char`. The implementation grows from `INIT_POWER` and checks invalid shifts/size overflow, but changing table power limits or probe macros could cause infinite probing or clustering.
- String pool pointer arithmetic assumes `start`, `ptr`, and `end` are internally consistent. The code contains defensive overflow/corruption checks, but user callbacks that corrupt parser internals would still be fatal.
- `poolCopyStringN` copies exactly `n` XML characters and does not append NUL. That is correct for internal entity text copies here, but unsafe if reused as a generic string-copy API.
- `build_model` uses `XML_Content.numchildren` temporarily as a job queue. Any code inspecting the output array before the loop completes would see invalid data; the current function keeps that state private.
- Accounting uses `ptrdiff_t bytesMore = after - before` after filtering unsafe token kinds. Callers must pass ordered pointers within the same buffer for all accounted tokens.
- `entityTrackingOnClose` decrements `currentDepth` without a local underflow guard; correctness depends on balanced open/close calls in parsing paths.
- `getDebugLevel` accepts any `strtoul` value that fully parses, with no upper bound in this helper. Callers must interpret large debug levels safely.

## Unresolved Cross-Chunk References

- The first lines of `setContext`, including the function signature and setup before line 7411, are outside this chunk.
- The exact layout of context strings produced by `getContext` is outside the requested range, though this chunk consumes entity names, `CONTEXT_SEP`, and prefix URI bindings from that format.
- Struct definitions and most macros used here are outside this chunk and must be merged from earlier research for a complete type/ownership model.
- Callers that guarantee cleanup after partial `dtdCopy`, `copyEntityTable`, `poolGrow`, or `build_model` failure are outside this chunk.
- The complete external entity parser creation sequence that preserves hash salt before `dtdCopy` and sets parent/root relationships is outside this chunk.
- The parser paths that update `dtd->scaffLevel`, `dtd->contentStringLen`, scaffold node `type`, `quant`, and `name` are outside this chunk.
- Public configuration APIs that set accounting thresholds and allocation tracking are outside this chunk.
