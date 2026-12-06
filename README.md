# xmip-core-contract-edi-edifact

The UN/EDIFACT (United Nations rules for Electronic Data Interchange for
Administration, Commerce and Transport) content contract, a technology of
[xmip-core-contract](https://github.com/xmip-io/xmip-core-contract).

Two claims. **Well-formedness is a given**: a sound interchange by ISO 9735,
service characters and release honored, `UNB`/`UNZ`, `UNH`/`UNT` and
`UNG`/`UNE` paired with matching references and counts. **Conformance once
a message type is bound**, `ORDERS` or `ORDERS:D:96A`: every message's
`UNH` is held to it.

An interchange is read by the Foundation's one segment walk
([xmip-core-message](https://github.com/xmip-io/xmip-core-message)'s
`segment`, which the EDIFACT shape sections by too), a segment at a time in
the service characters the `UNA` advises or the default set, releases
honored: `syntax::Interchange::walk` hands it the service characters and
holds each tag to three capitals or digits. The `UNA` is read by the EDIFACT
shape's one reader
([xmip-core-message-edi-edifact](https://github.com/xmip-io/xmip-core-message-edi-edifact)'s
`advice`), the shape of the same standard and the one technology this
contract depends on (ADR-0044, amendment 2026-11-15): a space advised as the
release character is none, as ISO 9735 syntax 3 says, so a value holding a
service character is refused on write. The contract walks the
interchange whole into the segments it checks, and the `edi` path technology
([xmip-core-path-edi](https://github.com/xmip-io/xmip-core-path-edi))
cuts only the segment it reads and walks the rest uncut, so a malformed
interchange is refused in the same words by both.

Every EDIFACT directory is a version of this one technology and lives here.
The segment tables that would hold a message to its directory's structure
are not built.

## The declaration

`src/declaration.rs`: `SETTINGS`, `reference`, the message type an
interchange carries, and `NAME`, `edi-edifact`, the word a Validate step's
`format` names it by ([Adding a
contract](../doc/adding-a-contract.md#the-declaration)).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
