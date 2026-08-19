# BITS v0.1 — Prototype

**BITS = Benin Intelligence & Territory System**

Prototype statique destiné à valider l'interface et la séparation des profils.

## Important

Cette version ne réalise **aucune authentification réelle** et ne doit recevoir aucun vrai NPI, matricule ou donnée sensible.

Le code de démonstration accepte le code `123456`.

Pour la production, l'authentification doit être réalisée côté serveur avec :
- vérification d'identité auprès d'une source officielle autorisée ;
- gestion des rôles et permissions côté serveur (RBAC/ABAC) ;
- MFA/OTP ;
- sessions sécurisées ;
- journalisation/audit ;
- chiffrement ;
- contrôle d'accès par dossier et périmètre ;
- procédures légales de conservation et de suppression.

GitHub Pages peut héberger **ce prototype uniquement**. Il ne doit pas servir de système de production pour des données policières ou judiciaires sensibles.
